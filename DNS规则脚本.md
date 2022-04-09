**处理DNS规则的脚本**

```
# 创建新的文件夹
mkdir -p ./tmp/
cd tmp
# ABP类型规则
dns=(
  "https://easylist.to/easylist/fanboy-annoyance.txt"
  "https://raw.githubusercontent.com/AdguardTeam/AdGuardSDNSFilter/gh-pages/Filters/filter.txt"
  "https://abp.oisd.nl/basic/"
  "https://easylist-downloads.adblockplus.org/easylistchina+easylist.txt"
  "https://easylist-downloads.adblockplus.org/easyprivacy.txt"
  "https://easylist.to/easylist/easyprivacy.txt"
  "https://www.fanboy.co.nz/r/fanboy-ultimate.txt"
  "https://raw.githubusercontent.com/hoshsadiq/adblock-nocoin-list/master/nocoin.txt"
  "https://raw.githubusercontent.com/DivineEngine/AdGuardFilter/master/filter.txt"
  "https://raw.githubusercontent.com/uniartisan/adblock_list/master/adblock_plus.txt"
)
# 普通hosts规则
hosts=(
  "https://adaway.org/hosts.txt"
  "https://raw.githubusercontent.com/ookangzheng/dbl-oisd-nl/master/hosts_light.txt"
  "https://raw.githubusercontent.com/jdlingyu/ad-wars/master/hosts"
  "https://raw.githubusercontent.com/StevenBlack/hosts/master/alternates/social/hosts"
)
# Acl4ssr的Clash去广告规则
clash=(
   "https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanAD.list"
   "https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanProgramAD.list"
   "https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanEasyList.list"
   "https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanEasyListChina.list"
   "https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/BanEasyPrivacy.list"
)
# 下为过期域名，勿动！
dead_hosts=(
  "https://raw.githubusercontent.com/notracking/hosts-blocklists-scripts/master/domains.dead.txt"
  "https://raw.githubusercontent.com/notracking/hosts-blocklists-scripts/master/hostnames.dead.txt"
)
# 允许域名列表
allow_domains=(
  "https://raw.githubusercontent.com/privacy-protection-tools/dead-horse/master/anti-ad-white-list.txt"
  "https://raw.githubusercontent.com/anudeepND/whitelist/master/domains/whitelist.txt"
  "https://raw.githubusercontent.com/anudeepND/whitelist/master/domains/optional-list.txt"
)
# 下载规则
for i in "${!hosts[@]}" "${!dns[@]}" "${!allow_domains[@]}" "${!dead_hosts[@]}" "${!clash[@]}"
do
  curl -m 60 --retry-delay 2 --retry 5 --parallel --parallel-immediate -k -L -C - -o "dns${i}.txt" --connect-timeout 60 -s "${dns[$i]}" |iconv -t utf-8 &
  curl -m 60 --retry-delay 2 --retry 5 --parallel --parallel-immediate -k -L -C - -o "hosts${i}.txt" --connect-timeout 60 -s "${hosts[$i]}" |iconv -t utf-8 &
  curl -m 60 --retry-delay 2 --retry 5 --parallel --parallel-immediate -k -L -C - -o "allow-domains${i}.txt" --connect-timeout 60 -s "${allow_domains[$i]}" |iconv -t utf-8 &
  curl -m 60 --retry-delay 2 --retry 5 --parallel --parallel-immediate -k -L -C - -o "dead-hosts${i}.txt" --connect-timeout 60 -s "${dead_hosts[$i]}" |iconv -t utf-8 &
  curl -m 60 --retry-delay 2 --retry 5 --parallel --parallel-immediate -k -L -C - -o "clash${i}.txt" --connect-timeout 60 -s "${clash[$i]}" |iconv -t utf-8 &
  # shellcheck disable=SC2181
done
wait
# 防止空行问题
file="$(ls|sort -u)"
for i in $file; do
  echo -e '\n' >> $i &
done
wait
# 开始处理clash规则
cat clash* \
 | grep -F 'DOMAIN-SUFFIX,' | sed 's/DOMAIN-SUFFIX,/127.0.0.1 /g' > hosts999.txt
# 处理hosts规则
cat hosts*.txt | sort -n| sed '/^$/d' | grep -v -E "^((#.*)|(\s*))$" \
 | grep -v -E "^[0-9\.:]+\s+(ip6\-)?(localhost|loopback)$" \
 | sed s/127.0.0.1/0.0.0.0/g | sed s/::/0.0.0.0/g |grep '0.0.0.0' |grep -Ev '.0.0.0.0 ' | sort \
 | uniq >base-src-hosts.txt
# Hosts规则转ABP规则
cat base-src-hosts.txt | sed '/^$/d' | grep -Ev '#|\$|@|!|/|\\|\*'\
 | grep -v -E "^((#.*)|(\s*))$" \
 | grep -v -E "^[0-9\.:]+\s+(ip6\-)?(localhost|loopback)$" \
 | sed 's/127.0.0.1 //' | sed 's/0.0.0.0 //' \
 | sed "s/^/||&/g" |sed "s/$/&^/g"| sed '/^$/d' \
 | grep -v '^#' | grep -v 'local' \
 | sort -n | uniq | awk '!a[$0]++' > abp-hosts.txt 

#将允许域名转换为ABP规则
cat allow-domains*.txt | sed '/^$/d' | grep -v '#' \
 | sed "s/^/@@||&/g" | sed "s/$/&^/g"  \
 | sort -n | uniq | awk '!a[$0]++' > pre-allow.txt 

# 提取正则规则
cat *.txt | sed '/^$/d' \
 |grep -E "^\/[a-z]([a-z]|\.)*\.$" \
 |sort -u > l.txt

# 提取过期域名
cat dead-hosts* \
 | sed "s/^/||&/g" | sed "s/$/&^/g" > deadblock.txt

# 合并规则
cat dns*.txt abp-hosts*.txt \
 | grep -E "^[(\@\@)|(\|\|)][^\/\^]+\^$" \
 | grep -Ev "([0-9]{1,3}.){3}[0-9]{1,3}" \
 | sort | uniq > ll.txt &
wait

cat l*.txt pre-allow1.txt \
 |grep -v '^!' | grep -E -v "^[\.||]+[com]+[\^]$" \
 |sort -n |uniq >> tmp1-dns1.txt #处理DNS规则

cat tmp1-dns1.txt deadblock.txt deadblock.txt \
 | sort -n |uniq -u > ../dns.txt #去重过期域名
#删除tmp目录
rm -rf tmp
# 至此 DNS规则基本完成
```
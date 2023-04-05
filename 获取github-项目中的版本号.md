**获取github 项目中的版本号**
1、获取正式版本号 getVersion "XTLS/Xray-core"

2、获取开发版本号 getVersion "XTLS/Xray-core" "dev"
```sh
# 获取github 项目中的最新版本号
getVersion(){
	versionType=""
	if [[ $2 = 'dev' ]];
	then
		versionType="/latest"
	else
		versionType=""
	fi
	echo $(wget -qO- -t1 -T2 "https://api.github.com/repos/${1}/releases${versionType}" | grep "tag_name" | head -n 1 | awk -F ":" '{print $2}' | sed 's/[^\.0-9A-Za-z]//g')
}
# 调用示例
# 传入项目名称（动态变化的路径部分）  "XTLS/Xray-core"

getVersion "XTLS/Xray-core"
```

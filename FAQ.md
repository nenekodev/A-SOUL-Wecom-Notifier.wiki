# 关于COOKIE

1、据反馈，抖音的cookie如果是用edge浏览器获取的则会提示data corrupted，而使用chrome则正常。可以试试。

2、抖音的cookie在www.douyin.com那一项里面，douyin.com那一项里面没有。

# 关于SCF

1、SCF的环境有点奇怪，虽然原理上触发器高于python3.6就能运行，不过据反馈3.7版本可能报错，所以在创建的时候各位请先尝试选择python3.6。

2、文中SCF的代码包请下载release中命名为 `UPLOAD-IT.zip` 的文件，系统自动生成的source code因为内嵌了一个文件夹因此会上传失败。

3、SCF服务其实有资源限制，超出了额度可能需要收费。但是SCF提供了一个优惠策略,你可以每月使用一元获取他们的资源优惠包，原则上应该够一个月的量了。 你可以从这里获取: https://cloud.tencent.com/act/pro/scf_pkg?from=15457

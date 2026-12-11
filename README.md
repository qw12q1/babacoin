# BABE 早期网站

## 这次改了什么

“Buy BABE” 按钮原来只写了 BABE 这个名字，Raydium 上同名的币可能有很多，买家可能买到假币。现在按钮直接带上 BABE 的合约（mint）地址，和主站 qw12q1/59 上 Jupiter 买币链接用的是同一个地址：

`CUpJnhJbfAUrfH5mgRTehC49x9TDz6wmvG3kHeQgXBup`

## 以后要换地址怎么改

在 `index.html` 和 `babe-site-final-v2/index.html` 里搜 `outputMint=`，把后面的地址换成新的代币地址即可。

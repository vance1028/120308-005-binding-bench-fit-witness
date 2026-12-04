# 儿童雪具更换时的装配测台与教练接收

## 现场口径

fittings 的 trial 绑定左右靴、板和夹具配置。bench 的 loaded 只代表装入，measured 的 result 来自合成流程。handoff 的 taken、returned 由现场 scan 指向部件。classes 的 need 可要求双侧配合。

siteTest 的已验结果只适用于所列 trial 和实际归属。练习没有真实人体数据。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 交班资料

handover-scenario.json 单独提供一次合成办理。先按数组顺序接收 before，之后每次只回放 branches 的一组现场来件。实物回架与通过装配分别记录。independent-verified 只适用于独立课程方案；它与成套合格不能互相代替。接下一组的实际领用不延续给上一组。现场办理缩小课程范围须有教练接受。

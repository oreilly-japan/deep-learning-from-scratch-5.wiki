# 『ゼロから作る Deep Learning ❺』の正誤表

下記の誤りがありました。お詫びして訂正いたします。

本ページに掲載されていない誤植など間違いを見つけた方は、[japan@oreilly.co.jp](<mailto:japan@oreilly.co.jp>)までお知らせください。

### 第1刷

|頁                   |誤  |正  |
|:--                  |:-- |:-- |
|ステップ3 P.56 表3-1 引数xの形状  |`(1`，`D)`もしくは`(D,)` |`(D，1)`もしくは`(D,)` |
|ステップ3 P.56 表3-1 引数muの形状 |`(1, D)`もしくは`(D,)`   |`(D, 1)`もしくは`(D,)` |
|ステップ3 P.56 L.16（表3-1直下） |`x`と`mu`は`(1, D)`の形状として、 |`x`と`mu`は`(D, 1)`の形状として、 |
|ステップ5 P.89 L.14（数式中）  |0.021... |0.082... |
|ステップ5 P.89 L.15  |約0.021  |約0.082  |
|ステップ5 P.90 図5-2 |![誤](https://github.com/user-attachments/assets/92dc1dea-bd88-4f19-b475-2ba8ada6ba92) |![正](https://github.com/user-attachments/assets/4849c5f1-3f47-4fea-b46f-95bf8fa4555a) |
|ステップ5 P.98 L.16（箇条書き） |式(5.5)のELBO(x;q,θ)は「sum-log」の形になっており、解析しやすい |式(5.6)のELBO(x;q,θ)は「sum-log」の形になっており、解析しやすい |
|ステップ5 P.111 最下行、P.112 L.4, 5、P.115 L.14 |`THESHOLD` |`THRESHOLD` |
|ステップ8 P.194 L.16 |表8-1を見るとはっきりするでしょう。 |表8-2を見るとはっきりするでしょう。 |
|ステップ8 P.206 最下行 |「8.4.2 ELBOの近似解」 |「8.5.2 ELBOの近似解」 |
|ステップ9 P.218 L.3  |内部では、図9-8の処理を行う         |内部では、図9-9の処理を行う         |
|ステップ10 P.253 L.9 |`t = pos_encoding(timesteps, self.time_dim)` |`t = pos_encoding(timesteps, self.time_embed_dim)` |
|付録A P.271 図A-2    |![誤](https://github.com/user-attachments/assets/655a3616-6437-4f4b-8a1c-82d372813788) |![正](https://github.com/user-attachments/assets/ca968d80-b5c9-45c2-8e6f-ee1c81ad03c1) |
|付録C P.289 L.6      |`eps`                               |`eps = torch.randn_like(sigma)`     |

<!--
|頁                 |誤  |正  |
|:--                |:-- |:-- |
|ステップ★ P.★ L.★ |★ |★ |
 -->


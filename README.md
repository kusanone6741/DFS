# DFS _depth frame synthesizer_

合成するフレームを作りfpsを大幅に向上させます。
---
### 仕組みについて
minecraftで画面を描画する際、描画が間に合わないことが時々あります。例えば急に視線を変えたりという一時的なものや高負荷なmodを導入しているような恒久的な場合です。それらはフレームレートの低下を招きゲームのUXが悪くなります。

そこで画面を描画するときに描画が間に合いそうかそうでないかを常に判断し、間に合わない場合はCPUで合成したフレームを追加します。

<img width="761" height="198" alt="画像1" src="https://github.com/user-attachments/assets/b0b81770-675b-4175-9c5d-5dda96e179b5"  />

_RAWが素のfpsで黄色の文字が合成後のfps_

---
### 特徴
- 改変元のmodより計算量を少なくして軽量化されています。
- 最高fpsを500から1024に変更しました。
- 描画しなくても良いところは描かず軽量化につなげています。

### 動作環境

- 4コア以上の高速なCPU
- NVIDIA GeForce GTX 1050以上又はRTX20シリーズ以降のGPUもしくはAMD Radeon RX Vega以上又はVega系統のiGpuもしくはIntel UHD graphics 610以上のiGPU

> それ以外でも動作するかも

### ギャラリー

<img width="390" height="99" alt="画像2" src="https://github.com/user-attachments/assets/b93bd660-241d-44df-a3d9-7412e55fbedc" />

_理論値のfpsを出している様子_

### 操作方法

初期設定はF9でフレーム合成のオンオフ、F10で設定です。

### ダウンロード

[DFS_X1](https://github.com/kusanone6741/DFS/releases/tag/DFS)

### 改変元

[frameGen](https://github.com/Screamix1/FrameGen)



  

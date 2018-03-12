デバイス API は，スマートフォン，タブレット，PCといった，様々なプラットフォームにおける差異を吸収するためのAPIです．

プラットフォーム種別によってgoto, gosubを行う `+onplatform` コマンドをはじめとした，いくつかのコマンドAPIを提供します．

## `+onplatform <platform>, <goto/gosub>, [#yes][, <#no>]`

### パラメーター

#### platform

条件判断対象のプラットフォームを指定する．次のものが指定できる．

- win
- windows
  - Windows を搭載したPC
- mac
- macos
  - macOS を搭載したPC．
- linux
  - Linux カーネルが動作しているPC．
- android
  - Android スマートデバイス，あるいはPC．
- ios
  - iOS 端末．
- iphone
  - iPhone.
- ipad
  - iPad.
- pc
  - PCスタンドアローンプレイヤー．
- smartdevice
  - タッチ可能なデバイス．
- editor
  - Unity エディター．
- player
  - ビルド済みプレイヤー．
- webgl
  - WebGLプレイヤー．

#### goto/gosub
ジャンプかサブルーチンかを指定．

#### #yes
プラットフォーム条件が合致する場合こちらにジャンプ，省略時はジャンプしない．

#### #no
プラットフォーム条件が合致しない場合こちらにジャンプ，省略時はジャンプしない．

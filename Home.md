# 1.基本設定

### 1.1.設定内容
ファイル名： .conf/config.ini
```
[setting]
# ディレクトリ設定
## 入力ディレクトリ
input_dir = ~/Pictures/Narrative Clip/maemori@kurobuta.jp/clip_81103d62
## 整理済み写真の移動先ディレクトリ
output_dir = ~/Pictures/Photos/public
## 破棄対象の写真を残す場合の移動先ディレクトリ（指定されない場合、対象の写真は破棄されます）
trash_dir = ~/Pictures/Photos/trash
## バックアップ先ディレクトリ（指定されない場合、バックアップは作成されません）
backup_dir = ~/Pictures/Photos/backup
# 動作設定
## デバッグモード: On(True), Off(False)
;debug = True
debug = False
## ピンボケ閾値: 数値が大きいほどピンボケ判定が厳しくなる
blurry_value = 80.0
## 類似判定閾値: 数値が大きいほど類似度が厳しくなる
compare_value = 30.0
## モザイク処理の有無: On(True), Off(False)
mosaic = True
;mosaic = False
# 処理対象外ファイル
move_files = .mp4,
# 除外対象ファイル
delete_files = .DS_Store, *.json, *.bin,

[thumbnail]
# サムネイルファイル名
filename = thumbnail.png
# 縮小サイズ(%)
reduced_size = 5.0
# サムネイルの横枚
number_horizontal = 10
# 余白用画像
blank_image = ./resource/BlankPhoto.jpg
```

## 2.顔認識設定

### 2.1.設定内容
ファイル名： ./conf/organize/config.ini
```
[cascade_file]
# 顔探索用設定ファイル
SIDE_FACE = ./resource/cascade/haarcascade_profileface.xml
;FRONT_FACE_DEFAULT = ./resource/cascade/haarcascade_frontalface_default.xml
FRONT_FACE_ALT = ./resource/cascade/haarcascade_frontalface_alt.xml
;FRONT_FACE_ALT2 = ./resource/cascade/haarcascade_frontalface_alt2.xml
FRONT_FACE_ALT_TREE = ./resource/cascade/haarcascade_frontalface_alt_tree.xml
;SMAILE = ./resource/cascade/haarcascade_smile.xml
;UPPERBODY = ./resource/cascade/haarcascade_upperbody.xml
;EYE = ./resource/cascade/haarcascade_eye.xml
;EYE_GLASSES = ./resource/cascade/haarcascade_eye_tree_eyeglasses.xml

[detect_multi_scale]
SCALE_FACTOR = 1.02
MIN_NEIGHBORS = 3
MIN_SIZE_X = 120
MIN_SIZE_Y = 120
```

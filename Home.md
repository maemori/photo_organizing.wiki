# 1.基本設定

### 1.1.設定内容
ファイル名： ./config.ini
```
[setting]
# ディレクトリ設定
## 入力ディレクトリ
input_dir = ./test/input_photo
;input_dir = ~/Pictures/Narrative Clip/maemori@kurobuta.jp/clip_81103d62
## 整理済み写真格納場所（モザイク処理あり）
public_dir = ./test/output_public_photo
;public__dir = ~/ownCloud/Photos/public
## 整理済み写真格納場所（モザイク処理なし）
private_dir = ./test/output_private_photo
;private_dir = ~/ownCloud/Photos/private
## 破棄写真格納ディレクトリ
trash_dir = ./test/trash
;trash_dir = ~/ownCloud/Photos/trash
## バックアップディレクトリ
backup_dir = ./test/backup
;backup_dir = ~/ownCloud/Photos/backup

# 動作設定
## デバッグモード: On(True), Off(False)
;debug = True
debug = False
## ピンボケ閾値: 数値が大きいほどピンボケ判定が厳しくなる
blurry_value = 105.0
## 類似判定閾値: 数値が大きいほど類似度が厳しくなる
compare_value = 40.0

# 除外対象ファイル
move_files = .mp4
delete_files = .DS_Store, *.json, *.bin',

[thumbnail]
# 縮小サイズ(%)
reduced_size = 5.0
# サムネイルの横枚
number_horizontal = 10
# 余白用画像
blank_image = ./resource/BlankPhoto.jpg
```

## 2.顔認識設定

### 2.1.設定内容
ファイル名： ./photo/config.ini
```
[cascade_file]a
# 顔探索用設定ファイル
SIDE_FACE = ./cascade/haarcascade_profileface.xml
;FRONT_FACE_DEFAULT = ./cascade/haarcascade_frontalface_default.xml
FRONT_FACE_ALT = ./cascade/haarcascade_frontalface_alt.xml
;FRONT_FACE_ALT2 = ./cascade/haarcascade_frontalface_alt2.xml
FRONT_FACE_ALT_TREE = ./cascade/haarcascade_frontalface_alt_tree.xml
;SMAILE = ./cascade/haarcascade_smile.xml
;UPPERBODY = ./cascade/haarcascade_upperbody.xml

[detect_multi_scale]
SCALE_FACTOR = 1.03
MIN_NEIGHBORS = 5
MIN_SIZE_X = 100
MIN_SIZE_Y = 100
```

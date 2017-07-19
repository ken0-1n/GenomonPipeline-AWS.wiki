##### GenomonPipeline(DNA解析)をAmazon Web Serviceで動かすための方法を記載
***
> > Amazon EC2インスタンスを起動する
* SSH鍵の作成をしておくこと

***
####  CfnClusterによるHPC環境の構築
#####  cfncluster インストール
```
$sudo pip install cfncluster
```

#####  cfncluster configの作成
```
$ mkdir –p .cfncluster/
$ vi .cfncluster/config
[global]
cluster_template = default　　# ここでの定義と[cluster xxxxx]のxxxxxとを一致させる
update_check = true 
sanity_check = true
　　　　
[aws]
aws_access_key_id = xxxxx # IAM>ユーザ>認証情報にあるアクセスキー
aws_secret_access_key = xxxxx # アクセスキー作成時にのみ知ることができる
aws_region_name = us-west-2
　　　　
[cluster default]
key_name = xxxxx # キーペア名を入力する
compute_instance_type = m4.xlarge
master_instance_type = m4.xlarge
vpc_settings = public　# ここでの定義と[vpc xxxxx]のxxxxxとを一致させる
initial_queue_size = 2
max_queue_size = 2
maintain_initial_size = true
ebs_settings = custom # ここでの定義と[ebs xxxxx]のxxxxxとを一致させる

[vpc public]
vpc_id = vpc-xxxxxx
master_subnet_id = subnet-xxxxxx

[ebs custom]
volume_size = 200
```
##### クラスタの作成
```
cfncluster create $cluster_name（適当な名前) --tags '{"User":"$ユーザ名"}’
```

##### マスターノードにログインする
```
ssh –i key ec2-user@MasterPublicIP
```

***
####  SGEの設定
##### 作業するときはrootユーザになる

```
$sudo su -
```

##### 計算ノードの所持している以上のメモリを要求できないように制限する

```
# mem_reqを定義に追加する
$ qconf -mc

mem_free    mf        MEMORY    <=    YES    NO     0     0
mem_req     mem_req   MEMORY    <=    YES    YES    8     0　← mem_reqを追加する
mem_total   mt        MEMORY    <=    YES    NO     0     0
(以下略)
```

```
# 計算ノードに設定を追加する
$ qconf -me $計算ノード

hostname              ip-xxx-xx-xx-xxx.compute.internal
load_scaling          NONE
complex_values        mem_req=16.000001G 　ノードの所持しているメモリサイズを指定する
(以下略)
```

***
####  Genomon Pipeline　（DNA解析） のインストール

export
```
export DRMAA_LIBRARY_PATH=/opt/sge/lib/lx-amd64/libdrmaa.so.1.0
export PYTHONPATH=/shared/genomon_pipeline-2.5.2/python2.7-packages/lib/python
```

ベースとなるツールのダウンロード
```
# GenomonPipelineダウンロード
wget https://github.com/Genomon-Project/GenomonPipeline/archive/v2.5.0.tar.gz
# 解凍してインストール(HGCスパコンで稼働している2.5.2のGenomonPipelineのバージョンは2.5.0)
python setup.py build install --home=/shared/genomon_pipeline-2.5.2/python2.7-packages

# ruffusダウンロード
wget https://github.com/bunbun/ruffus/archive/v2.6.3.tar.gz
# 解凍してインストール
python setup.py build install --home=/shared/genomon_pipeline-2.5.2/python2.7-packages

# drmaaインストール
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/drmaa-0.7.6 .
python setup.py build install --home=/shared/genomon_pipeline-2.5.2/python2.7-packages

# numpy
wget https://github.com/numpy/numpy/releases/download/v1.12.1/numpy-1.12.1.tar.gz
tar xzvf numpy-1.12.1.tar.gz
python setup.py build install --home=/shared/genomon_pipeline-2.5.2/python2.7-packages

# pysam
wget https://github.com/scipy/scipy/releases/download/v0.19.0/scipy-0.19.0.tar.gz
tar xzvf scipy-0.19.0.tar.gz
python setup.py build install --home=/shared/genomon_pipeline-2.5.2/python2.7-packages
```

shirokaneからGenomon設定ファイルのダウンロードする
```
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/genomon_pipeline-2.5.2/genomon_conf .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/genomon_pipeline-2.5.2/genomon_script .
```

shirokaneからdatabaseディレクトリをコピーする
とりあえずssh-keygenでペアキーを作成してshirokaneに登録しておく。
```
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/database/GRCh37 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/database/tabix .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/database/hotspot .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/database/bait .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/database/GenomonSV-0.4.0beta . 
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/database/sv_utils-0.4.0beta .
```

shirokaneからtoolをコピーする
buildディレクトリは削除してmakeし直しましょう。
```
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/samtools-1.2 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/bwa-0.7.8 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/biobambam-0.0.191 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/blat_x86_64 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/PCAP-core-dev.20150511 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/htslib-1.3 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/genomon_Rscripts-0.1.2 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonSV-0.4.2rc .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/sv_utils-0.4.0beta2 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonMutationFilter-0.2.1 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/EBFilter-0.2.1 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonFisher-0.2.0 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonMutationAnnotator-0.1.0 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonQC-2.0.0 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/paplot-0.5.2 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonPostAnalysis-1.4.0 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/mutation_util-0.5.0 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/GenomonHotspotCall-0.1.0 .
scp -i xxxxx -r user@slogin.hgc.jp:/home/w3varann/.genomon_local/genomon_pipeline-2.5.2/tools/bedtools-2.24.0 .
```
####  Genomonの実行
```
bash qsub_genomon_pipeline_HGC.sh dna sample.csv output.dir genomon.conf
```


***
#### AWSのEBSボリューム（アタッチ済み）をマウントする
```
# device nameを確認
lsblk
# マウント
sudo mkfs -t ext4  /shome
sudo mount /dev/xvdf /shome

```

#### AWSのEBSボリュームをNFSで共有する

```
サーバ側
sudo mkdir /shome
sudo chmod 777 /shome
sudo vim /etc/exports
追記 
/shome 172.31.0.0/16(rw,sync,no_root_squash)

クライアント側
sudo mkdir /shome
sudo chmod 777 /shome
vim /etc/fstab
追記 
${server-private-DNS}:/shome /shome nfs hard,intr,noatime,vers=3,_netdev 0 2
```

#### Amazon EFS をマウントする

```
$ sudo mount -t nfs4 -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2 file-system-DNS-name:/ ~/efs-mount-point 
```


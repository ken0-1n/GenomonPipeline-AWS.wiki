##### GenomonPipeline(DNA解析)をAmazon Web Serviceで動かすための方法を記載
***
> > Amazon EC2インスタンスを起動する
* SSH鍵、ファイヤーウォールの設定をしておく
* インスタンスタイプ:t2.micro

####  CfnClusterによるHPC環境の構築
#####  cfncluster インストール
```
$sudo pip install cfncluster
```

#####  cfncluster configの作成
```
$ mkdir –p .cfncluster/
$ aws s3 cp s3://cfn-handson-20170306/contents/cfnconfig .cfncluster/config --region $リージョン

$ vi .cfncluster/config
[global]
cluster_template = default
update_check = true
sanity_check = true
　　　　
[aws]
aws_access_key_id = XXXXXXXXXXXX
aws_secret_access_key = XXXXXXXXXXXX
aws_region_name = XXXXXXXXXXXX
　　　　
[cluster default]
key_name = XXXXXXXXXXXX
compute_instance_type = m4.xlarge
master_instance_type = m4.xlarge
vpc_settings = public
initial_queue_size = 2
max_queue_size = 2
maintain_initial_size = true
ebs_settings = custom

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

####  SGEの設定
##### 作業するときはrootユーザになる

```
$sudo su -
```

##### 計算ノードの所持している以上のメモリを要求できないように制限する。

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
complex_values        mem_req=16.000001G 　ノードの所持しているメモリサイズを指定する。
(以下略)
```

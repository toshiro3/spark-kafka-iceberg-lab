# spark-kafka-iceberg-lab

Spark Structured Streaming を使って Kafka → Iceberg へのストリーミング書き込みを検証するローカル環境です。

## 構成

```
┌─────────────────────────────────────────────────────────────────┐
│                        Docker Network                           │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────────────┐  │
│  │  Kafka   │───▶│  Spark   │───▶│  Iceberg (REST Catalog)  │  │
│  │ (KRaft)  │    │          │    │         + MinIO          │  │
│  └──────────┘    └──────────┘    └──────────────────────────┘  │
│       │                                                         │
│  ┌──────────┐                                                   │
│  │ Kafka UI │                                                   │
│  └──────────┘                                                   │
└─────────────────────────────────────────────────────────────────┘
```

| サービス | イメージ | 用途 |
|---------|---------|------|
| spark-iceberg | tabulario/spark-iceberg | Spark + Jupyter Notebook |
| rest | apache/iceberg-rest-fixture | Iceberg REST Catalog (Apache公式) |
| minio | minio/minio | S3互換オブジェクトストレージ |
| kafka | apache/kafka:4.1.1 | メッセージブローカー (KRaft mode) |
| kafka-ui | provectuslabs/kafka-ui | Kafka管理UI |
| mc | minio/mc | MinIOバケット初期化 |

## 起動方法

```bash
# 起動
docker compose up -d

# ログ確認
docker compose logs -f spark-iceberg

# 停止
docker compose down

# 完全削除（データ含む）
docker compose down -v
```

## クイックスタート

1. 環境を起動: `docker compose up -d`
2. http://localhost:8888 にアクセス
3. `00_environment_check.ipynb` を開いてセルを順番に実行
4. 各コンポーネント（Spark / Iceberg / Kafka）の接続を確認

## アクセス先

| サービス | URL |
|---------|-----|
| Jupyter Notebook | http://localhost:8888 |
| Spark Master UI | http://localhost:8080 |
| Spark Application UI | http://localhost:4040 |
| MinIO Console | http://localhost:9001 (admin/password) |
| Kafka UI | http://localhost:8082 |
| Iceberg REST Catalog | http://localhost:8181 |

## Spark設定

`tabulario/spark-iceberg` イメージには Iceberg 関連の jar が含まれていますが、Kafka connector は含まれていません。
Kafka と連携するには `spark.jars.packages` で追加します。

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder \
    .appName("Kafka to Iceberg") \
    # Kafka connector を追加
    .config("spark.jars.packages", "org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1") \
    # Iceberg 設定（イメージにプリセット済みだが明示的に記載）
    .config("spark.sql.extensions", "org.apache.iceberg.spark.extensions.IcebergSparkSessionExtensions") \
    .config("spark.sql.catalog.demo", "org.apache.iceberg.spark.SparkCatalog") \
    .config("spark.sql.catalog.demo.type", "rest") \
    .config("spark.sql.catalog.demo.uri", "http://rest:8181") \
    .config("spark.sql.catalog.demo.io-impl", "org.apache.iceberg.aws.s3.S3FileIO") \
    .config("spark.sql.catalog.demo.warehouse", "s3://warehouse/") \
    .config("spark.sql.catalog.demo.s3.endpoint", "http://minio:9000") \
    .config("spark.sql.defaultCatalog", "demo") \
    .getOrCreate()
```

### CLI から起動する場合

```bash
# pyspark
docker compose exec spark-iceberg pyspark \
    --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1

# spark-submit
docker compose exec spark-iceberg spark-submit \
    --packages org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1 \
    your_script.py
```

> **Note**: 初回実行時は Maven から jar をダウンロードするため、数十秒かかります。

## Kafka接続

コンテナ内からは `kafka:9092` で接続できます。

```python
# Kafka から読み込み
df = spark.readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", "kafka:9092") \
    .option("subscribe", "events") \
    .load()
```

## ディレクトリ構成

```
spark-kafka-iceberg-lab/
├── docker-compose.yml
├── README.md
├── notebooks/          # Jupyter Notebookファイル
├── warehouse/          # ローカルwarehouseディレクトリ（未使用）
└── scripts/            # ユーティリティスクリプト
```

## トラブルシューティング

### MinIOバケットが作成されない

```bash
# mcコンテナのログを確認
docker compose logs mc

# 手動でバケット作成
docker compose exec mc mc mb minio/warehouse --ignore-existing
```

### Kafkaに接続できない

```bash
# Kafkaの状態確認
docker compose exec kafka kafka-topics.sh --bootstrap-server localhost:9092 --list
```

### Sparkジョブが起動しない

```bash
# Sparkコンテナに入ってデバッグ
docker compose exec spark-iceberg bash
pyspark
```

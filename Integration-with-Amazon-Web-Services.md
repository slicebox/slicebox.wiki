## Amazon Simple Storage Service (S3)
Slicebox supports storing of images on local filesystem or on Amazon Web Services (AWS) S3 with file system as default configuration:

* `dicom-storage.file-system.path` - directory for image storage
* `dicom-storage.s3.bucket` - S3 bucket for images
* `dicom-storage.s3.prefix` - prefix for S3 keys, objects on S3 will be stored under path `prefix/key`
* `dicom-storage.config = ${slicebox.dicom-storage.file-system}` - use file system as storage

Slicebox S3 integration uses AWS Java SDK using TLS by default for storing of objects on S3 and enforces server side encryption on S3 (AES-256).

When running Slicebox on an AWS EC2 instance, it is recommended to use IAM roles to authorize access to the configured S3 bucket. On premises (local) Slicebox can only use S3 storage when valid AWS credentials are set - either as environment variables:

* `export AWS_ACCESS_KEY_ID=<your-aws-access-key-id>`
* `export AWS_SECRET_KEY=<your-aws-secret-key>`

 or as Java system properties:

* `aws.accessKeyId=<your-aws-access-key-id>`
* `aws.secretKey=<your-aws-secret-key>`

## Amazon Relational Database Service (RDS) for MySQL
Slicebox supports both H2 and MySQL as database engines. When running on an AWS EC2 instance it is recommended to use RDS MySql instead of the H2 DB, as any data on the ephemeral storage of an EC2 instance will be lost when it is terminated. Use `slicebox.conf` to configure your database connection:, i.e. for MySQL

* `database.path = "jdbc:mysql://<your-rds-endpoint>:3306/<your-db-name>?useSSL=true&sessionVariables=sql_mode='ANSI_QUOTES'"`
*  `database.user = "<your-db-user>"`
*  `database.password = "<your-db-password>"`


When required, metova-rails will setup CarrierWave based on your ENV. To enable this configuration, add "metova/carrierwave" to the `require` array in your Gemfile:

`gem 'metova', require: ['metova/carrierwave']`

Setting the following ENV variables will configure CarrierWave appropriately. In the test environment, file storage will be used and processing will be disabled.

```
ENV['AWS_S3_BUCKET_NAME']
ENV['AWS_S3_ACCESS_KEY_ID']
ENV['AWS_S3_SECRET_ACCESS_KEY']
ENV['CLOUDFRONT_URL']
```

`ENV['CLOUDFRONT_URL']` is optional. If set, it will configure `config.asset_host` so that CarrierWave will pull from your Cloudfront distribution.
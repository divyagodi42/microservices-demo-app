# Online Boutique (application code)

A sample online shop made of 10 gRPC microservices and a web frontend. Services are written in Go, C#, Node.js, Python and Java.

This repository contains the application source only:

- `src/frontend/` - web frontend (Go)
- `src/productcatalogservice/`, `src/cartservice/`, `src/checkoutservice/`, `src/currencyservice/`, `src/paymentservice/`, `src/shippingservice/`, `src/emailservice/`, `src/recommendationservice/`, `src/adservice/` - backend services
- `src/loadgenerator/` - traffic generator used for testing
- `src/shoppingassistantservice/` - optional AI shopping assistant service
- `protos/` - gRPC service definitions shared by the services

## Origin and license

This code is copied from [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo) (upstream commit `097f332bca595d1fa12c1550cf993467bbf5dab3`), which is licensed under the Apache License 2.0. The full license is in [LICENSE](LICENSE). The original project and its authors are Google LLC and contributors. Deployment, infrastructure and CI files were not copied.

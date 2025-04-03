```
└── micro service
    ├── OrderApplication.java
    └── app
        ├── global
        │   ├── config
        │   │   ├── FeignClientConfig.java
        │   │   ├── QuerydslConfig.java
        │   │   └── SwaggerConfig.java
        │   ├── exception
        │   │   └── OrderErrorCode.java
        │   ├── feign
        │   │   └── FeignClientErrorDecoder.java
        │   ├── filter
        │   │   └── LoggingFilter.java
        │   └── utils
        │       └── QuerydslUtil.java
        └── order
            ├── application
            │   ├── client
            │   │   ├── CompanyClient.java
            │   │   ├── DeliveryClient.java
            │   │   └── ProductClient.java
            │   ├── dto
            │   │   ├── request
            │   │   │   ├── GetProductsApplicationResponseDto.java
            │   │   │   ├── SaveDeliveryApplicationRequestDto.java
            │   │   │   ├── SaveOrderApplicationRequestDto.java
            │   │   │   ├── SearchOrderConditionDto.java
            │   │   │   └── UpdateStocksApplicationRequestDto.java
            │   │   └── response
            │   │       ├── CancelDeliveryApplicationResponseDto.java
            │   │       ├── CancelOrderApplicationResponseDto.java
            │   │       ├── GetCompanyApplicationResponseDto.java
            │   │       ├── GetOrderDetailApplicationResponseDto.java
            │   │       ├── IGetOrderDetailApplicationResponseDto.java
            │   │       ├── InternalConfirmOrderApplicationResponseDto.java
            │   │       ├── InternalUpdateOrderStatusApplicationResponseDto.java
            │   │       ├── SaveDeliveryApplicationResponseDto.java
            │   │       ├── SearchOrderApplicationResponseDto.java
            │   │       └── UpdateStocksApplicationResponseDto.java
            │   └── usecase
            │       ├── OrderService.java
            │       └── OrderServiceImpl.java
            ├── domain
            │   ├── criteria
            │   │   └── SearchOrderCriteria.java
            │   ├── entity
            │   │   ├── Order.java
            │   │   ├── OrderItem.java
            │   │   ├── OrderItems.java
            │   │   └── OrdererInfo.java
            │   ├── enums
            │   │   └── OrderStatus.java
            │   ├── projection
            │   │   └── SearchOrderProjection.java
            │   └── repository
            │       └── OrderRepository.java
            ├── infrastructure
            │   ├── CompanyClientImpl.java
            │   ├── DeliveryClientImpl.java
            │   ├── ProductClientImpl.java
            │   ├── feign
            │   │   ├── CompanyFeignClient.java
            │   │   ├── DeliveryFeignClient.java
            │   │   ├── ProductFeignClient.java
            │   │   └── dto
            │   │       ├── request
            │   │       │   ├── CancelDeliveryRequestDto.java
            │   │       │   ├── SaveDeliveryRequestDto.java
            │   │       │   └── UpdateStocksRequestDto.java
            │   │       └── response
            │   │           ├── CancelDeliveryResponseDto.java
            │   │           ├── GetCompanyResponseDto.java
            │   │           ├── GetProductsResponseDto.java
            │   │           ├── SaveDeliveryResponseDto.java
            │   │           └── UpdateStocksResponseDto.java
            │   └── persistence
            │       └── jpa
            │           ├── OrderJpaRepository.java
            │           ├── OrderJpaRepositoryCustom.java
            │           └── OrderJpaRepositoryCustomImpl.java
            └── presentation
                ├── OrderController.java
                ├── OrderInternalController.java
                └── dto
                    ├── request
                    │   ├── InternalUpdateOrderStatusRequestDto.java
                    │   └── SaveOrderRequestDto.java
                    └── response
                        ├── CancelOrderResponseDto.java
                        ├── GetOrderDetailResponseDto.java
                        ├── IGetOrderDetailResponseDto.java
                        ├── InternalConfirmOrderResponseDto.java
                        ├── InternalUpdateOrderStatusResponseDto.java
                        └── SearchOrderResponseDto.java

```
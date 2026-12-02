## [5.0.3](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/5.0.2...5.0.3) (2026-12-02)


### Bug Fixes

* **redis-cache:** keep the legacy standalone host and port on save and at runtime ([b1d5888](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/b1d58888b5d70250574a8bf8fdad8f5e621f44d1))

## [5.0.2](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/5.0.1...5.0.2) (2026-11-27)


### Bug Fixes

* **schema:** accept legacy boolean ssl in the resource configuration ([e43b176](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/e43b17663362296b14e3c0ad00c0b88afa0581ce))

## [5.0.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/5.0.0...5.0.1) (2026-07-29)


### Bug Fixes

* **redis-cache:** Added legacy check for setSsl ([#91](https://github.com/gravitee-io/gravitee-resource-cache-redis/issues/91)) ([5cd8841](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/5cd88419ffe80465ebe3f2704656a37cd3c4745e))

# [5.0.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.2.1...5.0.0) (2026-06-23)


### Bug Fixes

* **redis-cache:** fail open on Redis errors so an outage degrades to no-cache [APIM-14356] ([aac386f](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/aac386f17b74f961ece750c7b686ddd42daf5d74))
* **redis-cache:** move pool/timeout config to gravitee.yml (revert 6b98fb9) ([28e63e9](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/28e63e9980301129a284cb1ea90f23c6ee7b575f))


* feat(redis-cache)!: require java 21 and apim 4.12 ([ef0ce56](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/ef0ce563acb983240e4ffae9c931c3d8b609a243))


### Features

* **redis-cache:** override getBinaryAsync/putBinaryAsync for binary-safe values (APIM-13628) ([6e335df](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/6e335dfc798a7c6d469bea8df20dda97dbb5e8a9))


### BREAKING CHANGES

* plugin requires Java 21 at runtime and APIM 4.12+.
gravitee-parent 22.6.0 -> 24.0.2 raises the compile target from Java 17 to 21.
gravitee-apim BOM is pinned to 4.12.0-SNAPSHOT for the new VertxRedisClientFactory
client-sharing contract.

## [4.2.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.2.0...4.2.1) (2026-04-23)


### Bug Fixes

* **redis-cache:** move pool/timeout config to gravitee.yml (revert 6b98fb9) ([7696155](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/7696155c14c17dae201e0889d46442616c1020d6))

# [4.2.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.1.0...4.2.0) (2026-04-16)


### Features

* **redis-cache:** move pool/timeout config from gravitee.yml to per-API resource form ([6b98fb9](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/6b98fb9971ed6b00f73f7d9521b96bfc13c04c83))

# [4.1.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.0.4...4.1.0) (2026-04-15)


### Features

* **redis-cache:** rewrite with Vert.x Redis client (APIM-13556) ([86c2126](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/86c21268c42d3fb40ce4a19487cfdcd896886bf3))

## [4.0.4](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.0.3...4.0.4) (2026-04-03)


### Bug Fixes

* **redis-cache:** destroy LettuceConnectionFactory on resource stop (APIM-13439) ([3a79ca0](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/3a79ca03106af21bcf35e5f91c0a05c281f6cb46))

## [4.0.3](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.0.2...4.0.3) (2025-12-05)


### Bug Fixes

* remove provided scope from commons-pool2 ([d9a26fc](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/d9a26fc121b1db276c44768663b746d4dd9e805d))

## [4.0.2](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.0.1...4.0.2) (2025-11-18)


### Bug Fixes

* bump lettuce and spring-data-redis dependencies ([825f630](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/825f630385be4f9ac7ed26021e2f319ccfbc26af))

## [4.0.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/4.0.0...4.0.1) (2025-01-17)


### Bug Fixes

* udpate schema form for EL and secrets support ([65a9d29](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/65a9d2955b8ea77acd88b039208b80ec87ad3c27))

# [4.0.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/3.1.0...4.0.0) (2025-01-09)


### chore

* ack for BC ([bac00f7](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/bac00f7b71b71e51a958c7b1bdf3da1607647cd7))


### BREAKING CHANGES

* use of secret-api 1.0.0

# [3.1.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/3.0.0...3.1.0) (2025-01-09)


### Bug Fixes

* reinstate commons pool as a dependency ([b22823c](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/b22823c0df3d992d6f2f667548b67309d9eb783c))


### Features

* add EL via annotation processor support and secrets ([a381747](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/a3817476837788e6124599838539ee56b0b9e6c0))
* rework pom management ([0741c9a](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/0741c9a90a721f0f5bf55052691c5915833c73b8))

# [3.1.0-alpha.3](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/3.1.0-alpha.2...3.1.0-alpha.3) (2025-01-07)


### Bug Fixes

* reinstate commons pool as a dependency ([b22823c](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/b22823c0df3d992d6f2f667548b67309d9eb783c))

# [3.1.0-alpha.2](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/3.1.0-alpha.1...3.1.0-alpha.2) (2025-01-07)


### Features

* rework pom management ([0741c9a](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/0741c9a90a721f0f5bf55052691c5915833c73b8))

# [3.1.0-alpha.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/3.0.0...3.1.0-alpha.1) (2025-01-07)


### Features

* add EL via annotation processor support and secrets ([a381747](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/a3817476837788e6124599838539ee56b0b9e6c0))

# [3.0.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/2.0.0...3.0.0) (2024-12-30)


### Bug Fixes

* **deps:** bump gravitee-gateway-api ([5dca38b](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/5dca38bb89a51dee1a69603b7dad8f7be3d82831))


### Features

* update cache provider api ([1b5cdce](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/1b5cdce98c9cc37323f3853c76c5d4862ed7e787))


### BREAKING CHANGES

* requires gravitee-gateway-api 3.9.0+ & resource-cache-provider-api 2.0.0+

# [3.0.0-alpha.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/2.0.0...3.0.0-alpha.1) (2024-12-30)


### Bug Fixes

* **deps:** bump gravitee-gateway-api ([5dca38b](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/5dca38bb89a51dee1a69603b7dad8f7be3d82831))


### Features

* update cache provider api ([1b5cdce](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/1b5cdce98c9cc37323f3853c76c5d4862ed7e787))


### BREAKING CHANGES

* requires gravitee-gateway-api 3.9.0+ & resource-cache-provider-api 2.0.0+

# [3.0.0-alpha.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/2.0.0...3.0.0-alpha.1) (2024-11-12)


### Features

* update cache provider api ([8022fc3](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/8022fc32fb1266dfa5f2a1c5647feeb0e28e9d99))


### BREAKING CHANGES

* requires gravitee-gateway-api 3.9.0+ & resource-cache-provider-api 2.0.0+

# [2.0.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.5.0...2.0.0) (2024-09-27)


### Features

* rework schema-form to use new GioJsonSchema Ui component ([e047513](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/e047513248b76f22c7cc9f113c8ef698d4a29c7f))


### BREAKING CHANGES

* rework schema-form

# [1.5.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.4.0...1.5.0) (2024-09-27)


### Features

* **release:** compatibility issue 1.4.0 introduced a breaking change ([0200cb4](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/0200cb4371d89ca4b994a49e29580cb229ae2a9e))

# [1.4.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.3.0...1.4.0) (2024-07-12)


### Features

* rework schema-form to use new GioJsonSchema Ui component ([5f08b0c](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/5f08b0c6daafe89304863cac3ecd40110a0b1edf))

# [1.3.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.2.0...1.3.0) (2023-03-17)


### Bug Fixes

* **deps:** bump dependencies ([7a18ca5](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/7a18ca58294bb95577986a1319422e8e1dc694a5))


### Features

* rename 'jupiter' package in 'reactive' ([39e045c](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/39e045c85d43af4b3f10305d5dd24752f3da9e05))

# [1.3.0-alpha.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.2.0...1.3.0-alpha.1) (2023-03-13)


### Features

* rename 'jupiter' package in 'reactive' ([4fb6401](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/4fb6401959a84a025f2e0d5423a19ce2102060dd))

# [1.2.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.1.0...1.2.0) (2022-09-02)


### Features

* improve execution context structure ([1cd894f](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/1cd894ff48ae41adf8569323c77fd981089097e7)), closes [gravitee-io/issues#8386](https://github.com/gravitee-io/issues/issues/8386)

# [1.1.0](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.0.1...1.1.0) (2022-06-10)


### Features

* **jupiter:** implement getCache with jupiter ExecutionContext ([ea96ff2](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/ea96ff232f208ccd40202289f94f17fcca07e27b))

## [1.0.1](https://github.com/gravitee-io/gravitee-resource-cache-redis/compare/1.0.0...1.0.1) (2022-02-22)


### Bug Fixes

* resolve form configuration ([985be4f](https://github.com/gravitee-io/gravitee-resource-cache-redis/commit/985be4f7ce6e6bd026cf375905cd8e10da346c28)), closes [gravitee-io/issues#7172](https://github.com/gravitee-io/issues/issues/7172)

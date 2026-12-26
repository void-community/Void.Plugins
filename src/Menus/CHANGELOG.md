# Changelog

## [26.12.0](https://github.com/void-community/Void.Plugins/compare/Menus-v0.1.3...Menus-v26.12.0) (2026-12-26)


### Features

* Bump Void.Data from 0.1.15 to 26.12.0 ([#94](https://github.com/void-community/Void.Plugins/issues/94)) ([c832df2](https://github.com/void-community/Void.Plugins/commit/c832df28448d2373e7886138ef6437a57e063ed8))

## [0.1.3](https://github.com/void-community/Void.Plugins/compare/Menus-v0.1.2...Menus-v0.1.3) (2026-11-01)


### Bug Fixes

* **menus:** upgrade received packets before decoding them ([#83](https://github.com/void-community/Void.Plugins/issues/83)) ([8f49c5c](https://github.com/void-community/Void.Plugins/commit/8f49c5c936d97174152debf47de1ac0d720d31e8))

## [0.1.2](https://github.com/void-community/Void.Plugins/compare/Menus-v0.1.1...Menus-v0.1.2) (2026-11-01)


### Features

* **menus:** click the held hotbar item on left click ([#81](https://github.com/void-community/Void.Plugins/issues/81)) ([fe418eb](https://github.com/void-community/Void.Plugins/commit/fe418eb371588f979057c61885e42afcc6a59ff2))

## [0.1.1](https://github.com/void-community/Void.Plugins/compare/Menus-v0.1.0...Menus-v0.1.1) (2026-11-01)


### Bug Fixes

* **menus:** guard the delayed backend inventory resync ([#78](https://github.com/void-community/Void.Plugins/issues/78)) ([150724a](https://github.com/void-community/Void.Plugins/commit/150724a39e422fb4201775b795e251f8605a80f8))

## [0.1.0](https://github.com/void-community/Void.Plugins/compare/Menus-v0.0.7...Menus-v0.1.0) (2026-11-01)


### ⚠ BREAKING CHANGES

* **menus:** MenuService.CurrentMenu is now a read-only property instead of a public field.
* **menus:** MenuService.InventoryMenu is now a read-only property instead of a public field. Use SetInventoryMenuAsync to set it.

### Features

* **menus:** add click callbacks, menu events and item updates ([#75](https://github.com/void-community/Void.Plugins/issues/75)) ([391ba17](https://github.com/void-community/Void.Plugins/commit/391ba17d99a8ad5bd22bb6f9f756e0e9f9f55d0a))


### Bug Fixes

* **menus:** let menus own the player inventory per player ([#74](https://github.com/void-community/Void.Plugins/issues/74)) ([e0fef83](https://github.com/void-community/Void.Plugins/commit/e0fef8387227d77efd851ec41df062515e8e2460))
* **menus:** limit backend resyncs and block pick item while owning the inventory ([#77](https://github.com/void-community/Void.Plugins/issues/77)) ([e8d9847](https://github.com/void-community/Void.Plugins/commit/e8d984767ac923f962cee1299b6a64c9e0b0ec22))
* **menus:** undo client click prediction and send menus as container content ([#72](https://github.com/void-community/Void.Plugins/issues/72)) ([76ca0df](https://github.com/void-community/Void.Plugins/commit/76ca0df68201d2fbb09eac53049be0e56eb08f56))

## [0.0.7](https://github.com/void-community/Void.Plugins/compare/Menus-v0.0.6...Menus-v0.0.7) (2026-10-20)


### Features

* Bump Void.Data, Void.Minecraft and Void.Proxy.Api ([fdb404f](https://github.com/void-community/Void.Plugins/commit/fdb404fe2b773e1a7a83b538c32f7d12e89d643f))


### Bug Fixes

* packet ids and transformations in TabLists, Menus and BossBars ([#69](https://github.com/void-community/Void.Plugins/issues/69)) ([799d23f](https://github.com/void-community/Void.Plugins/commit/799d23fd056ca246f1a984347b1e8eba5ed2859c))
* **player-positions:** map movement packets for 1.7.2 to latest ([#68](https://github.com/void-community/Void.Plugins/issues/68)) ([c4c1514](https://github.com/void-community/Void.Plugins/commit/c4c1514821accc281d19732869f2fb75d6f29515))

## [0.0.6](https://github.com/Shonz1/Void.Plugins/compare/Menus-v0.0.5...Menus-v0.0.6) (2026-05-13)


### Features

* use data component registry ([#45](https://github.com/Shonz1/Void.Plugins/issues/45)) ([45eb95d](https://github.com/Shonz1/Void.Plugins/commit/45eb95d76e5efbe3fa8d3a3ddf89c6c4dc720420))

## [0.0.5](https://github.com/Shonz1/Void.Plugins/compare/Menus-v0.0.4...Menus-v0.0.5) (2026-04-14)


### Features

* Bump Void.Data from 0.1.10 to 0.1.11 ([#40](https://github.com/Shonz1/Void.Plugins/issues/40)) ([7965722](https://github.com/Shonz1/Void.Plugins/commit/7965722242a38d8d8459ecda44cf50cef19987e2))

## [0.0.4](https://github.com/Shonz1/Void.Plugins/compare/Menus-v0.0.3...Menus-v0.0.4) (2026-04-14)


### Features

* bump dependencies ([#35](https://github.com/Shonz1/Void.Plugins/issues/35)) ([546cc40](https://github.com/Shonz1/Void.Plugins/commit/546cc40db614a13138757cf734158ff29e68a70b))

## [0.0.3](https://github.com/Shonz1/Void.Plugins/compare/Menus-v0.0.2...Menus-v0.0.3) (2026-01-28)


### Features

* add ClickSlotAsync method to handle menu slot clicks ([0f9967c](https://github.com/Shonz1/Void.Plugins/commit/0f9967c46fb14c96cf3a24122ffd9224a78a2cb7))
* introduce ClickType enum and update MenuItem and MenuService for click handling ([769034b](https://github.com/Shonz1/Void.Plugins/commit/769034bfc7e1da4af5fd1775e660bbedd404752d))
* **Menus:** add container property support ([a8b8111](https://github.com/Shonz1/Void.Plugins/commit/a8b8111b58be354c48a0eef2eeca01ecbdc59d6b))
* **Menus:** migrate to scoped services ([d9532a8](https://github.com/Shonz1/Void.Plugins/commit/d9532a805d2196d34ec2d3903f75dc45c0261150))
* remove player menu on disconnect or server change ([f4b06c2](https://github.com/Shonz1/Void.Plugins/commit/f4b06c2941bf6592d36f7f8b9680900b585b9dcd))
* update to 1.21.8 ([532f776](https://github.com/Shonz1/Void.Plugins/commit/532f776d76db70bc9a3fc6d7067bb508ff235f78))
* update to latest Void and use Data library ([48a207d](https://github.com/Shonz1/Void.Plugins/commit/48a207d5de8bb45667fcf7c7025d6d43858c3c07))
* update to slnx ([ee38a61](https://github.com/Shonz1/Void.Plugins/commit/ee38a61bdfbbf29e2e34d8643113b1c72ca87f6b))
* update to support new proxy version ([c516c05](https://github.com/Shonz1/Void.Plugins/commit/c516c05f475aba827a20cc3f1c668bb3ddf8fd9a))
* use new dependency injection ([f6e1981](https://github.com/Shonz1/Void.Plugins/commit/f6e198169fc1bb6bbb9d8f1d30801c650b22654e))

## [0.0.2](https://github.com/Shonz1/Void.Plugins/compare/Menus-v0.0.1...Menus-v0.0.2) (2026-01-28)


### Features

* add ClickSlotAsync method to handle menu slot clicks ([0f9967c](https://github.com/Shonz1/Void.Plugins/commit/0f9967c46fb14c96cf3a24122ffd9224a78a2cb7))
* introduce ClickType enum and update MenuItem and MenuService for click handling ([769034b](https://github.com/Shonz1/Void.Plugins/commit/769034bfc7e1da4af5fd1775e660bbedd404752d))
* **Menus:** add container property support ([a8b8111](https://github.com/Shonz1/Void.Plugins/commit/a8b8111b58be354c48a0eef2eeca01ecbdc59d6b))
* **Menus:** migrate to scoped services ([d9532a8](https://github.com/Shonz1/Void.Plugins/commit/d9532a805d2196d34ec2d3903f75dc45c0261150))
* remove player menu on disconnect or server change ([f4b06c2](https://github.com/Shonz1/Void.Plugins/commit/f4b06c2941bf6592d36f7f8b9680900b585b9dcd))
* update to 1.21.8 ([532f776](https://github.com/Shonz1/Void.Plugins/commit/532f776d76db70bc9a3fc6d7067bb508ff235f78))
* update to latest Void and use Data library ([48a207d](https://github.com/Shonz1/Void.Plugins/commit/48a207d5de8bb45667fcf7c7025d6d43858c3c07))
* update to slnx ([ee38a61](https://github.com/Shonz1/Void.Plugins/commit/ee38a61bdfbbf29e2e34d8643113b1c72ca87f6b))
* update to support new proxy version ([c516c05](https://github.com/Shonz1/Void.Plugins/commit/c516c05f475aba827a20cc3f1c668bb3ddf8fd9a))
* use new dependency injection ([f6e1981](https://github.com/Shonz1/Void.Plugins/commit/f6e198169fc1bb6bbb9d8f1d30801c650b22654e))

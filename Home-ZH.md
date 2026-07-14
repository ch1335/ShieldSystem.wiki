[English](Home) | **中文**

欢迎来到 ShieldSystem 护盾系统 Wiki!

本页面介绍如何通过 KubeJS 脚本创建自定义护盾类型,以及如何使用 `ShieldAPI` 操作护盾。

# 创建新的护盾类型

```js
StartupEvents.registry("shield_system:shield_type", event => {
    //创建一个永久存在的简单单位护盾
    event.create("kubejs_test_unit")
        .createSimpleUnitShield()

    //创建一个简单护盾组,该护盾组中的单位护盾永久存在
    event.create("kubejs_test_group")
        .createSimpleGroupShield()

    //创建一个持续 5 秒、属于护盾组的护盾
    event.create("kubejs_test_time")
        .createTimeLimitedShield(20 * 5)

    //创建一个在 5 秒内持续衰减、属于护盾组的护盾
    event.create("kubejs_test_decay")
        .createDecayShield(20 * 5)


    //以下为进阶部分
    event.create("kubejs_custom_1")
        //添加护盾提供器
        .shieldFactory(
            //使用单位护盾构造器为 builder 提供 kjs 对象,便于管理
            () => UnitShieldBuilder.of((initAmount) => new TestShield(initAmount))
                //每刻调用 (tick)
                .tick((kubeUnitShield, living) => {
                    kubeUnitShield.getKubeObject().tick(kubeUnitShield, living)
                })
                //保存 (save)
                .save((kubeUnitShield, living) => {
                    kubeUnitShield.getKubeObject().save(kubeUnitShield, living)
                })
                //加载 (load)
                .load((kubeUnitShield, living) => {
                    kubeUnitShield.getKubeObject().load(kubeUnitShield, living)
                })
                //由于这是单位护盾,不应提供单位护盾构造器,而应直接提供一个单位护盾,因此调用 .create(0)
                .build().create(0)
        )

    event.create("kubejs_cunstom_2")
        .shieldFactory(
            //使用护盾组
            () => new GroupShield(
                   //使用单位护盾构造器为 builder 提供 kjs 对象,便于管理
                UnitShieldBuilder.of((initAmount) => new TestShield(initAmount))
                    .tick((kubeUnitShield, living) => {
                        kubeUnitShield.getKubeObject().tick(kubeUnitShield, living)
                    })
                    .save((kubeUnitShield, living) => {
                        kubeUnitShield.getKubeObject().save(kubeUnitShield, living)
                    })
                    .load((kubeUnitShield, living) => {
                        kubeUnitShield.getKubeObject().load(kubeUnitShield, living)
                    })
                    //由于这是护盾组,没有初始护盾,因此这里提供单位护盾构造器,无需调用 .create(0)
                    .build()
            )
        )
})


function TestShield(initAmount) {
    this.initAmount = initAmount
}

/**
 * @param {$KubeUnitShield_<TestShield} kubeUnitShield
 * @param {$LivingEntity_} living
 */
TestShield.prototype.tick = function (kubeUnitShield, living) {
    kubeUnitShield.reduceShieldAmount(this.initAmount / 100)

}

/**
 * @param {$KubeUnitShield_<TestShield} kubeUnitShield
 * @param {$LivingEntity_} living
 */
TestShield.prototype.save = function (kubeUnitShield, living) {

}

/**
 * @param {$KubeUnitShield_<TestShield} kubeUnitShield
 * @param {$LivingEntity_} living
 */
TestShield.prototype.load = function (kubeUnitShield, living) {

}
/**
 * @param {$LivingEntity_} living
 */


TestShield.prototype.sendMessage = function (living) {
    living.sendSystemMessage(this.initAmount)
}

ShieldSystemEvents.RegisterShieldPriority(event => {
    //注册护盾优先级,未注册优先级的护盾不会生效
    event.addShieldType("kubejs:kubejs_test_group")
    event.addShieldType("kubejs:kubejs_test_time")
    event.addShieldType("kubejs:kubejs_test_decay")
})
```

# ShieldAPI

```js
EntityEvents.afterHurt(event => {
//向护盾添加护盾值有两种情况:
//如果目标护盾是护盾组,则会根据提供的护盾值创建一个单位护盾,然后将该单位护盾添加到护盾组中
//如果目标护盾是单位护盾,则会在原有护盾值的基础上直接增加护盾值
    ShieldAPI.addShieldAmount(event.entity, "kubejs:kubejs_test_decay", 80)

    //减少护盾值
    ShieldAPI.reduceShieldAmount(event.entity, "kubejs:kubejs_test_decay", 40)
    //获取护盾实例
    var shieldInstance = ShieldAPI.getShieldInstance(event.entity, "kubejs:kubejs_test_decay")

    //本模组为你提供了两种默认护盾类型,无需注册即可直接使用。

    //添加一个持续衰减 5 秒的 10 点护盾
    ShieldAPI.addCommonDecayShield(event.entity,10,100)

    //为玩家添加一个持续 5 秒的护盾
    ShieldAPI.addCommonTimeLimitedShield(event.entity,10,100)
})
```

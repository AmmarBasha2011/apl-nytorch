Last updated: 2026-12-07

# مكتبة nytorch للغة APL

مكتبة nytorch للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `nytorch`.

## التثبيت

```
عمار مكتبة تحميل nytorch
```

أو من داخل مشروعك:

```apl
استورد nytorch
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `nytorch`، فلازم تكون متسطبة:

```
pip install nytorch
```

## الكلمات اللي بتضيفها

**223 عنصراً عربياً** (الدوال: 218، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `نيتورتش_أساس_إنشاء_جديد_جمّع` | `nytorch.base.create_new_group` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب` | `nytorch.base.ParticleDataImp` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_أضف_بارامس` | `nytorch.base.ParticleDataImp.add_params` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_أضف_مودوليس` | `nytorch.base.ParticleDataImp.add_modules` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_إنشاء` | `nytorch.base.ParticleDataImp.create` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_احذف_بارامس` | `nytorch.base.ParticleDataImp.remove_params` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_احذف_مودوليس` | `nytorch.base.ParticleDataImp.remove_modules` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_اسيجن` | `nytorch.base.ParticleDataImp.assign` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_انسخ` | `nytorch.base.ParticleDataImp.copy` | دالة |
| `نيتورتش_أساس_بارتيكل_بيانات_يمب_ينيت_كيرنيل` | `nytorch.base.ParticleDataImp.init_kernel` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب` | `nytorch.base.VersionDataImp` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_احذف_بارامس` | `nytorch.base.VersionDataImp.remove_params` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_احذف_مودوليس` | `nytorch.base.VersionDataImp.remove_modules` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_انسخ` | `nytorch.base.VersionDataImp.copy` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_جلب_جارباج_بارامس` | `nytorch.base.VersionDataImp.get_garbage_params` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_جلب_جارباج_مودوليس` | `nytorch.base.VersionDataImp.get_garbage_modules` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_جلب_سوب_بارامس` | `nytorch.base.VersionDataImp.get_sub_params` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_جلب_سوب_مودوليس` | `nytorch.base.VersionDataImp.get_sub_modules` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_ينيت_بارتيكل` | `nytorch.base.VersionDataImp.init_particle` | دالة |
| `نيتورتش_أساس_فيرسيون_بيانات_يمب_ينيت_كيرنيل` | `nytorch.base.VersionDataImp.init_kernel` | دالة |
| `نيتورتش_أساس_نيتو_مودول_أساس` | `nytorch.base.NytoModuleBase` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب` | `nytorch.particle_module.PMProduct` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_بارتيكل` | `nytorch.particle_module.PMProduct.particle` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_بيناري_وبيراتور` | `nytorch.particle_module.PMProduct.binary_operator` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_راند` | `nytorch.particle_module.PMProduct.rand` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_راندن` | `nytorch.particle_module.PMProduct.randn` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_فروم_بارام_ضرب` | `nytorch.particle_module.PMProduct.from_ParamProduct` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_كلون` | `nytorch.particle_module.PMProduct.clone` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_مودول` | `nytorch.particle_module.PMProduct.module` | دالة |
| `نيتورتش_بارتيكل_مودول_PM_ضرب_وناري_وبيراتور` | `nytorch.particle_module.PMProduct.unary_operator` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول` | `nytorch.particle_module.ParticleModule` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول_امسح_كيرنيل_ريف` | `nytorch.particle_module.ParticleModule.clear_kernel_ref` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول_ريستور_كيرنيل_ريف` | `nytorch.particle_module.ParticleModule.restore_kernel_ref` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول_ضرب` | `nytorch.particle_module.ParticleModule.product` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول_ضرب_2` | `nytorch.particle_module.ParticleModule.product_` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول_فوروارد` | `nytorch.particle_module.ParticleModule.forward` | دالة |
| `نيتورتش_بارتيكل_مودول_بارتيكل_مودول_كلون_فروم` | `nytorch.particle_module.ParticleModule.clone_from` | دالة |
| `نيتورتش_بارتيكل_مودول_جلب_نيتو_مودول` | `nytorch.particle_module.GetNytoModule` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_بارام_بارتيكل_وبداتير` | `nytorch.particle_updater.AddParamParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_بارام_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.AddParamParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_بارام_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.AddParamParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_بارام_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.AddParamParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_بارام_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.AddParamParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_مودول_بارتيكل_وبداتير` | `nytorch.particle_updater.AddModuleParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_مودول_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.AddModuleParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_مودول_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.AddModuleParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_مودول_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.AddModuleParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_أضف_مودول_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.AddModuleParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بارام_بارتيكل_وبداتير` | `nytorch.particle_updater.DelParamParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بارام_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.DelParamParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بارام_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.DelParamParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بارام_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.DelParamParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بارام_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.DelParamParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بوفير_بارتيكل_وبداتير` | `nytorch.particle_updater.DelBufferParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بوفير_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.DelBufferParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بوفير_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.DelBufferParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بوفير_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.DelBufferParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_بوفير_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.DelBufferParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_مودول_بارتيكل_وبداتير` | `nytorch.particle_updater.DelModuleParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_مودول_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.DelModuleParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_مودول_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.DelModuleParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_مودول_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.DelModuleParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ديل_مودول_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.DelModuleParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ريجيستير_بوفير_بارتيكل_وبداتير` | `nytorch.particle_updater.RegisterBufferParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ريجيستير_بوفير_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.RegisterBufferParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ريجيستير_بوفير_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.RegisterBufferParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ريجيستير_بوفير_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.RegisterBufferParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ريجيستير_بوفير_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.RegisterBufferParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_بارام_لاشيء_بارتيكل_وبداتير` | `nytorch.particle_updater.SetParamNoneParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_بارام_لاشيء_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.SetParamNoneParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_بارام_لاشيء_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.SetParamNoneParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_بارام_لاشيء_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.SetParamNoneParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_بارام_لاشيء_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.SetParamNoneParticleUpdater.set_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_مودول_لاشيء_بارتيكل_وبداتير` | `nytorch.particle_updater.SetModuleNoneParticleUpdater` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_مودول_لاشيء_بارتيكل_وبداتير_شغّل` | `nytorch.particle_updater.SetModuleNoneParticleUpdater.run` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_مودول_لاشيء_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.particle_updater.SetModuleNoneParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_مودول_لاشيء_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.particle_updater.SetModuleNoneParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_بارتيكل_وبداتير_ضبط_مودول_لاشيء_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.particle_updater.SetModuleNoneParticleUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_بارام_فيرسيون_وبداتير` | `nytorch.version_updater.AddParamVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_بارام_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.AddParamVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_بارام_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.AddParamVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_بارام_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.AddParamVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_مودول_فيرسيون_وبداتير` | `nytorch.version_updater.AddModuleVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_مودول_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.AddModuleVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_مودول_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.AddModuleVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_أضف_مودول_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.AddModuleVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بارام_فيرسيون_وبداتير` | `nytorch.version_updater.DelParamVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بارام_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.DelParamVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بارام_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.DelParamVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بارام_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.DelParamVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بوفير_فيرسيون_وبداتير` | `nytorch.version_updater.DelBufferVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بوفير_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.DelBufferVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بوفير_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.DelBufferVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_بوفير_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.DelBufferVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_مودول_فيرسيون_وبداتير` | `nytorch.version_updater.DelModuleVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_مودول_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.DelModuleVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_مودول_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.DelModuleVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ديل_مودول_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.DelModuleVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ريجيستير_بوفير_فيرسيون_وبداتير` | `nytorch.version_updater.RegisterBufferVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ريجيستير_بوفير_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.RegisterBufferVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ريجيستير_بوفير_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.RegisterBufferVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ريجيستير_بوفير_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.RegisterBufferVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_بارام_لاشيء_فيرسيون_وبداتير` | `nytorch.version_updater.SetParamNoneVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_بارام_لاشيء_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.SetParamNoneVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_بارام_لاشيء_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.SetParamNoneVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_بارام_لاشيء_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.SetParamNoneVersionUpdater.set_version_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_مودول_لاشيء_فيرسيون_وبداتير` | `nytorch.version_updater.SetModuleNoneVersionUpdater` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_مودول_لاشيء_فيرسيون_وبداتير_شغّل` | `nytorch.version_updater.SetModuleNoneVersionUpdater.run` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_مودول_لاشيء_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.version_updater.SetModuleNoneVersionUpdater.set_particle_data` | دالة |
| `نيتورتش_فيرسيون_وبداتير_ضبط_مودول_لاشيء_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.version_updater.SetModuleNoneVersionUpdater.set_version_data` | دالة |
| `نيتورتش_كيرنال_بارتيكل` | `nytorch.kernal.Particle` | دالة |
| `نيتورتش_كيرنال_بارتيكل_بيانات` | `nytorch.kernal.ParticleData` | دالة |
| `نيتورتش_كيرنال_بارتيكل_بيانات_انسخ` | `nytorch.kernal.ParticleData.copy` | دالة |
| `نيتورتش_كيرنال_بارتيكل_بيانات_ينيت_كيرنال` | `nytorch.kernal.ParticleData.init_kernal` | دالة |
| `نيتورتش_كيرنال_بارتيكل_راند` | `nytorch.kernal.Particle.rand` | دالة |
| `نيتورتش_كيرنال_بارتيكل_راندن` | `nytorch.kernal.Particle.randn` | دالة |
| `نيتورتش_كيرنال_بارتيكل_ضرب` | `nytorch.kernal.Particle.product` | دالة |
| `نيتورتش_كيرنال_بارتيكل_ضرب_2` | `nytorch.kernal.Particle.product_` | دالة |
| `نيتورتش_كيرنال_بارتيكل_كلون` | `nytorch.kernal.Particle.clone` | دالة |
| `نيتورتش_كيرنال_بارتيكل_كيرنال` | `nytorch.kernal.ParticleKernal` | دالة |
| `نيتورتش_كيرنال_بارتيكل_كيرنال_إنشاء` | `nytorch.kernal.ParticleKernal.create` | دالة |
| `نيتورتش_كيرنال_بارتيكل_كيرنال_بارتيكل_حدّث` | `nytorch.kernal.ParticleKernal.particle_update` | دالة |
| `نيتورتش_كيرنال_بارتيكل_كيرنال_ديتاتش` | `nytorch.kernal.ParticleKernal.detach` | دالة |
| `نيتورتش_كيرنال_بارتيكل_كيرنال_فيرسيون_حدّث` | `nytorch.kernal.ParticleKernal.version_update` | دالة |
| `نيتورتش_كيرنال_بارتيكل_وبداتير` | `nytorch.kernal.ParticleUpdater` | دالة |
| `نيتورتش_كيرنال_بارتيكل_وبداتير_شغّل` | `nytorch.kernal.ParticleUpdater.run` | دالة |
| `نيتورتش_كيرنال_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.kernal.ParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_كيرنال_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.kernal.ParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_كيرنال_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.kernal.ParticleUpdater.set_version_data` | دالة |
| `نيتورتش_كيرنال_ضرب` | `nytorch.kernal.Product` | دالة |
| `نيتورتش_كيرنال_ضرب_بارتيكل` | `nytorch.kernal.Product.particle` | دالة |
| `نيتورتش_كيرنال_ضرب_راند` | `nytorch.kernal.Product.rand` | دالة |
| `نيتورتش_كيرنال_ضرب_راندن` | `nytorch.kernal.Product.randn` | دالة |
| `نيتورتش_كيرنال_ضرب_كلون` | `nytorch.kernal.Product.clone` | دالة |
| `نيتورتش_كيرنال_فيرسيون_بيانات` | `nytorch.kernal.VersionData` | دالة |
| `نيتورتش_كيرنال_فيرسيون_بيانات_انسخ` | `nytorch.kernal.VersionData.copy` | دالة |
| `نيتورتش_كيرنال_فيرسيون_بيانات_ينيت_بارتيكل` | `nytorch.kernal.VersionData.init_particle` | دالة |
| `نيتورتش_كيرنال_فيرسيون_بيانات_ينيت_كيرنال` | `nytorch.kernal.VersionData.init_kernal` | دالة |
| `نيتورتش_كيرنال_فيرسيون_كيرنال` | `nytorch.kernal.VersionKernal` | دالة |
| `نيتورتش_كيرنال_فيرسيون_كيرنال_انسخ` | `nytorch.kernal.VersionKernal.copy` | دالة |
| `نيتورتش_كيرنال_فيرسيون_كيرنال_بارتيكل_حدّث` | `nytorch.kernal.VersionKernal.particle_update` | دالة |
| `نيتورتش_كيرنال_فيرسيون_كيرنال_ديل_التالي_فيرسيون` | `nytorch.kernal.VersionKernal.del_next_version` | دالة |
| `نيتورتش_كيرنال_فيرسيون_كيرنال_فيرسيون_حدّث` | `nytorch.kernal.VersionKernal.version_update` | دالة |
| `نيتورتش_كيرنال_فيرسيون_وبداتير` | `nytorch.kernal.VersionUpdater` | دالة |
| `نيتورتش_كيرنال_فيرسيون_وبداتير_شغّل` | `nytorch.kernal.VersionUpdater.run` | دالة |
| `نيتورتش_كيرنال_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.kernal.VersionUpdater.set_particle_data` | دالة |
| `نيتورتش_كيرنال_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.kernal.VersionUpdater.set_version_data` | دالة |
| `نيتورتش_كيرنيل_بارتيكل` | `nytorch.kernel.Particle` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_بيانات` | `nytorch.kernel.ParticleData` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_بيانات_انسخ` | `nytorch.kernel.ParticleData.copy` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_بيانات_ينيت_كيرنيل` | `nytorch.kernel.ParticleData.init_kernel` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_راند` | `nytorch.kernel.Particle.rand` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_راندن` | `nytorch.kernel.Particle.randn` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_ضرب` | `nytorch.kernel.Particle.product` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_ضرب_2` | `nytorch.kernel.Particle.product_` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_كلون` | `nytorch.kernel.Particle.clone` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_كيرنيل` | `nytorch.kernel.ParticleKernel` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_كيرنيل_إنشاء` | `nytorch.kernel.ParticleKernel.create` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_كيرنيل_بارتيكل_حدّث` | `nytorch.kernel.ParticleKernel.particle_update` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_كيرنيل_ديتاتش` | `nytorch.kernel.ParticleKernel.detach` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_كيرنيل_فيرسيون_حدّث` | `nytorch.kernel.ParticleKernel.version_update` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_وبداتير` | `nytorch.kernel.ParticleUpdater` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_وبداتير_شغّل` | `nytorch.kernel.ParticleUpdater.run` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_وبداتير_ضبط_التالي_فيرسيون_بيانات` | `nytorch.kernel.ParticleUpdater.set_next_version_data` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.kernel.ParticleUpdater.set_particle_data` | دالة |
| `نيتورتش_كيرنيل_بارتيكل_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.kernel.ParticleUpdater.set_version_data` | دالة |
| `نيتورتش_كيرنيل_ضرب` | `nytorch.kernel.Product` | دالة |
| `نيتورتش_كيرنيل_ضرب_بارتيكل` | `nytorch.kernel.Product.particle` | دالة |
| `نيتورتش_كيرنيل_ضرب_راند` | `nytorch.kernel.Product.rand` | دالة |
| `نيتورتش_كيرنيل_ضرب_راندن` | `nytorch.kernel.Product.randn` | دالة |
| `نيتورتش_كيرنيل_ضرب_كلون` | `nytorch.kernel.Product.clone` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_بيانات` | `nytorch.kernel.VersionData` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_بيانات_انسخ` | `nytorch.kernel.VersionData.copy` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_بيانات_ينيت_بارتيكل` | `nytorch.kernel.VersionData.init_particle` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_بيانات_ينيت_كيرنيل` | `nytorch.kernel.VersionData.init_kernel` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_كيرنيل` | `nytorch.kernel.VersionKernel` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_كيرنيل_انسخ` | `nytorch.kernel.VersionKernel.copy` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_كيرنيل_بارتيكل_حدّث` | `nytorch.kernel.VersionKernel.particle_update` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_كيرنيل_ديل_التالي_فيرسيون` | `nytorch.kernel.VersionKernel.del_next_version` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_كيرنيل_فيرسيون_حدّث` | `nytorch.kernel.VersionKernel.version_update` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_وبداتير` | `nytorch.kernel.VersionUpdater` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_وبداتير_شغّل` | `nytorch.kernel.VersionUpdater.run` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_وبداتير_ضبط_بارتيكل_بيانات` | `nytorch.kernel.VersionUpdater.set_particle_data` | دالة |
| `نيتورتش_كيرنيل_فيرسيون_وبداتير_ضبط_فيرسيون_بيانات` | `nytorch.kernel.VersionUpdater.set_version_data` | دالة |
| `نيتورتش_متيب_بارام_إعداد` | `nytorch.mtype.ParamConfig` | دالة |
| `نيتورتش_متيب_بارام_إعداد_انسخ` | `nytorch.mtype.ParamConfig.copy` | دالة |
| `نيتورتش_متيب_مودول_ميتا` | `nytorch.mtype.ModuleMeta` | دالة |
| `نيتورتش_متيب_مودول_ميتا_انسخ` | `nytorch.mtype.ModuleMeta.copy` | دالة |
| `نيتورتش_مودول_بارام_ضرب` | `nytorch.module.ParamProduct` | دالة |
| `نيتورتش_مودول_بارام_ضرب_بارتيكل` | `nytorch.module.ParamProduct.particle` | دالة |
| `نيتورتش_مودول_بارام_ضرب_بيناري_وبيراتور` | `nytorch.module.ParamProduct.binary_operator` | دالة |
| `نيتورتش_مودول_بارام_ضرب_راند` | `nytorch.module.ParamProduct.rand` | دالة |
| `نيتورتش_مودول_بارام_ضرب_راندن` | `nytorch.module.ParamProduct.randn` | دالة |
| `نيتورتش_مودول_بارام_ضرب_كلون` | `nytorch.module.ParamProduct.clone` | دالة |
| `نيتورتش_مودول_بارام_ضرب_مودول` | `nytorch.module.ParamProduct.module` | دالة |
| `نيتورتش_مودول_بارام_ضرب_وناري_وبيراتور` | `nytorch.module.ParamProduct.unary_operator` | دالة |
| `نيتورتش_مودول_بيناري_لامبدا_غلاف` | `nytorch.module.binary_lambda_wrapper` | دالة |
| `نيتورتش_مودول_ضرب_إلى_مودول` | `nytorch.module.product_to_module` | دالة |
| `نيتورتش_مودول_ضرب_اسيجن_إلى_مودول` | `nytorch.module.product_assign_to_module` | دالة |
| `نيتورتش_مودول_مودول_إلى_ضرب` | `nytorch.module.module_to_product` | دالة |
| `نيتورتش_مودول_نيتو_مودول` | `nytorch.module.NytoModule` | دالة |
| `نيتورتش_مودول_نيتو_مودول_أضف_مودول` | `nytorch.module.NytoModule.add_module` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ابلي_بارام_إعداد` | `nytorch.module.NytoModule.apply_param_config` | دالة |
| `نيتورتش_مودول_نيتو_مودول_تاوتش` | `nytorch.module.NytoModule.touch` | دالة |
| `نيتورتش_مودول_نيتو_مودول_جلب_بارام_يد` | `nytorch.module.NytoModule.get_param_id` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ديتاتش` | `nytorch.module.NytoModule.detach` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ريجيستير_باراميتير` | `nytorch.module.NytoModule.register_parameter` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ريجيستير_بوفير` | `nytorch.module.NytoModule.register_buffer` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ضبط_بارام_إعداد` | `nytorch.module.NytoModule.set_param_config` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ضرب` | `nytorch.module.NytoModule.product` | دالة |
| `نيتورتش_مودول_نيتو_مودول_ضرب_2` | `nytorch.module.NytoModule.product_` | دالة |
| `نيتورتش_مودول_نيتو_مودول_كلون_فروم` | `nytorch.module.NytoModule.clone_from` | دالة |
| `نيتورتش_مودول_وناري_لامبدا_غلاف` | `nytorch.module.unary_lambda_wrapper` | دالة |
| `نيتورتش_وتيلس_انسخ_مودول` | `nytorch.utils.copy_module` | دالة |
| `نيتورتش_وتيلس_انسخ_مودوليس` | `nytorch.utils.copy_modules` | دالة |
| `نيتورتش_وتيلس_كلون_بارام` | `nytorch.utils.clone_param` | دالة |
| `نيتورتش_وتيلس_كلون_بارامس` | `nytorch.utils.clone_params` | دالة |
| `نيتورتش_وتيلس_ماك_مودوليس_ريف` | `nytorch.utils.make_modules_ref` | دالة |
| `نيتورتش_أساس_ROOT_مودول_ID` | `nytorch.base.ROOT_MODULE_ID` | ثابت |
| `نيتورتش_بارتيكل_مودول_ROOT_مودول_ID` | `nytorch.particle_module.ROOT_MODULE_ID` | ثابت |
| `نيتورتش_بارتيكل_وبداتير_ROOT_مودول_ID` | `nytorch.particle_updater.ROOT_MODULE_ID` | ثابت |
| `نيتورتش_متيب_ROOT_مودول_ID` | `nytorch.mtype.ROOT_MODULE_ID` | ثابت |
| `نيتورتش_مودول_ROOT_مودول_ID` | `nytorch.module.ROOT_MODULE_ID` | ثابت |

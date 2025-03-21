# nestjs-i18n-context-patcher

You can use this library to fix a common problem with [nestjs-i18n](https://github.com/toonvanstrijp/nestjs-i18n) `WARN [I18nService] context type: <X> not supported`

There are multiple context types in other libraries that cause this error:
[telegraf](https://github.com/sgerodes/nestjs-telegraf-i18n/issues/2)
[necord]( https://github.com/toonvanstrijp/nestjs-i18n/issues/619)
[hasura_event](https://github.com/toonvanstrijp/nestjs-i18n/issues/479)
etc.

With this library you can suppress that warning without changing any other functionality. The patch can be applied to any context type.


## Telegraf
If you use the TelegrafI18nModule for telegraf you are good to go, no more changes needed. The context type "telegraf" will not cause any warnings.

```
import { TelegrafI18nModule } from 'nestjs-telegraf-i18n';

...

  imports: [ TelegrafI18nModule ]

```

If you dont want to use the TelegrafI18nModule but want to suppress the warning use the patcher. 

```
import { TelegrafI18nContextGetterPatcher } from 'nestjs-telegraf-i18n';

...

  providers: [
    TelegrafI18nContextGetterPatcher
  ]
```

## Other context types. necord, hasura_event, etc.

If you need to suppress warnings for other context types, instantiate the patcher with a factory:
```
import { I18nContextGetterPatcher } from 'nestjs-telegraf-i18n';

...

    providers: [
        {
            provide: I18nContextGetterPatcher,
            useFactory: () => new I18nContextGetterPatcher('necord'),
        },
    ],
```

You can also apply the patch to multiple context types at once:
```
import { I18nContextGetterPatcher } from 'nestjs-telegraf-i18n';

... 

    providers: [
        {
            provide: I18nContextGetterPatcher,
            useFactory: () => new I18nContextGetterPatcher(['necord', 'hasura_event']), 
        },
    ],
```

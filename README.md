Last updated: 2026-12-06

# مكتبة clize للغة APL

مكتبة clize للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `clize`.

## التثبيت

```
عمار مكتبة تحميل clize
```

أو من داخل مشروعك:

```apl
استورد clize
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `clize`، فلازم تكون متسطبة:

```
pip install clize
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 210، الثوابت: 3).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `كليز_باراميتيرس_ارجومينت_مزخرف` | `clize.parameters.argument_decorator` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير` | `clize.parameters.DecoratedArgumentParameter` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير_ابلي_جينيريك_أعلام` | `clize.parameters.DecoratedArgumentParameter.apply_generic_flags` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير_اقرأ_ارجومينت` | `clize.parameters.DecoratedArgumentParameter.read_argument` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير_بريبار_هيلب` | `clize.parameters.DecoratedArgumentParameter.prepare_help` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير_جلب_ميتا` | `clize.parameters.DecoratedArgumentParameter.get_meta` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير_كويرك_قيمة` | `clize.parameters.DecoratedArgumentParameter.coerce_value` | دالة |
| `كليز_باراميتيرس_ديكوراتيد_ارجومينت_باراميتير_ونساتيسفيد` | `clize.parameters.DecoratedArgumentParameter.unsatisfied` | دالة |
| `كليز_باراميتيرس_فورواردير_باراميتير` | `clize.parameters.ForwarderParameter` | دالة |
| `كليز_باراميتيرس_فورواردير_باراميتير_ابلي_جينيريك_أعلام` | `clize.parameters.ForwarderParameter.apply_generic_flags` | دالة |
| `كليز_باراميتيرس_فورواردير_باراميتير_اقرأ_ارجومينت` | `clize.parameters.ForwarderParameter.read_argument` | دالة |
| `كليز_باراميتيرس_فورواردير_باراميتير_جلب_فبا` | `clize.parameters.ForwarderParameter.get_fba` | دالة |
| `كليز_باراميتيرس_فورواردير_باراميتير_ريديسباتش_شورت_ارج` | `clize.parameters.ForwarderParameter.redispatch_short_arg` | دالة |
| `كليز_باراميتيرس_قيمة_ينسيرتير` | `clize.parameters.value_inserter` | دالة |
| `كليز_باراميتيرس_مابيد_باراميتير` | `clize.parameters.MappedParameter` | دالة |
| `كليز_باراميتيرس_مابيد_باراميتير_اقرأ_ارجومينت` | `clize.parameters.MappedParameter.read_argument` | دالة |
| `كليز_باراميتيرس_مابيد_باراميتير_شو_قائمة` | `clize.parameters.MappedParameter.show_list` | دالة |
| `كليز_باراميتيرس_مابيد_باراميتير_قيم_تابل` | `clize.parameters.MappedParameter.values_table` | دالة |
| `كليز_باراميتيرس_مابيد_باراميتير_كويرك_قيمة` | `clize.parameters.MappedParameter.coerce_value` | دالة |
| `كليز_باراميتيرس_مابيد_باراميتير_هيلب_بارينس` | `clize.parameters.MappedParameter.help_parens` | دالة |
| `كليز_باراميتيرس_مولتي` | `clize.parameters.multi` | دالة |
| `كليز_باراميتيرس_مولتي_خيار_باراميتير` | `clize.parameters.MultiOptionParameter` | دالة |
| `كليز_باراميتيرس_مولتي_خيار_باراميتير_بوست_بارس` | `clize.parameters.MultiOptionParameter.post_parse` | دالة |
| `كليز_باراميتيرس_مولتي_خيار_باراميتير_جلب_كوليكتيون` | `clize.parameters.MultiOptionParameter.get_collection` | دالة |
| `كليز_باراميتيرس_مولتي_خيار_باراميتير_ونساتيسفيد` | `clize.parameters.MultiOptionParameter.unsatisfied` | دالة |
| `كليز_باراميتيرس_ينسيرتير_باراميتير` | `clize.parameters.InserterParameter` | دالة |
| `كليز_باراميتيرس_ينسيرتير_بوسيتيونال_باراميتير` | `clize.parameters.InserterPositionalParameter` | دالة |
| `كليز_باراميتيرس_ينسيرتير_بوسيتيونال_باراميتير_اقرأ_ارجومينت` | `clize.parameters.InserterPositionalParameter.read_argument` | دالة |
| `كليز_باراميتيرس_ينسيرتير_بوسيتيونال_باراميتير_ونساتيسفيد` | `clize.parameters.InserterPositionalParameter.unsatisfied` | دالة |
| `كليز_باراميتيرس_ينسيرتير_ناميد_باراميتير` | `clize.parameters.InserterNamedParameter` | دالة |
| `كليز_باراميتيرس_ينسيرتير_ناميد_باراميتير_ونساتيسفيد` | `clize.parameters.InserterNamedParameter.unsatisfied` | دالة |
| `كليز_بارسير_ألحق_ارجومينتس` | `clize.parser.AppendArguments` | دالة |
| `كليز_بارسير_ألحق_ارجومينتس_جلب_كوليكتيون` | `clize.parser.AppendArguments.get_collection` | دالة |
| `كليز_بارسير_التيرنات_كوماند_باراميتير` | `clize.parser.AlternateCommandParameter` | دالة |
| `كليز_بارسير_التيرنات_كوماند_باراميتير_اقرأ_ارجومينت` | `clize.parser.AlternateCommandParameter.read_argument` | دالة |
| `كليز_بارسير_باراميتير` | `clize.parser.Parameter` | دالة |
| `كليز_بارسير_باراميتير_ابلي_جينيريك_أعلام` | `clize.parser.Parameter.apply_generic_flags` | دالة |
| `كليز_بارسير_باراميتير_اقرأ_ارجومينت` | `clize.parser.Parameter.read_argument` | دالة |
| `كليز_بارسير_باراميتير_بريبار_هيلب` | `clize.parser.Parameter.prepare_help` | دالة |
| `كليز_بارسير_باراميتير_بوست_بارس` | `clize.parser.Parameter.post_parse` | دالة |
| `كليز_بارسير_باراميتير_جلب_فول_اسم` | `clize.parser.Parameter.get_full_name` | دالة |
| `كليز_بارسير_باراميتير_جلب_كل_ناميس` | `clize.parser.Parameter.get_all_names` | دالة |
| `كليز_بارسير_باراميتير_شو_هيلب` | `clize.parser.Parameter.show_help` | دالة |
| `كليز_بارسير_باراميتير_شو_هيلب_بارينس` | `clize.parser.Parameter.show_help_parens` | دالة |
| `كليز_بارسير_باراميتير_علم` | `clize.parser.ParameterFlag` | دالة |
| `كليز_بارسير_باراميتير_هيلب_بارينس` | `clize.parser.Parameter.help_parens` | دالة |
| `كليز_بارسير_باراميتير_ونساتيسفيد` | `clize.parser.Parameter.unsatisfied` | دالة |
| `كليز_بارسير_باراميتير_ويث_ساورك_يكويفالينت` | `clize.parser.ParameterWithSourceEquivalent` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة` | `clize.parser.ParameterWithValue` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_افتراضي_قيمة` | `clize.parser.ParameterWithValue.default_value` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_افتراضي_قيمة_يف_نون_ساورك_افتراضي` | `clize.parser.ParameterWithValue.default_value_if_non_source_default` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_اقرأ_ارجومينت` | `clize.parser.ParameterWithValue.read_argument` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_بوست_بارس` | `clize.parser.ParameterWithValue.post_parse` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_جلب_قيمة` | `clize.parser.ParameterWithValue.get_value` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_ضبط_قيمة` | `clize.parser.ParameterWithValue.set_value` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_كويرك_قيمة` | `clize.parser.ParameterWithValue.coerce_value` | دالة |
| `كليز_بارسير_باراميتير_ويث_قيمة_هيلب_بارينس` | `clize.parser.ParameterWithValue.help_parens` | دالة |
| `كليز_بارسير_بارسيد_انوتاتيون` | `clize.parser.ParsedAnnotation` | دالة |
| `كليز_بارسير_بوس_باراميتير` | `clize.parser.pos_parameter` | دالة |
| `كليز_بارسير_بوسيتيونال_باراميتير` | `clize.parser.PositionalParameter` | دالة |
| `كليز_بارسير_بوسيتيونال_باراميتير_ضبط_قيمة` | `clize.parser.PositionalParameter.set_value` | دالة |
| `كليز_بارسير_بوسيتيونال_باراميتير_هيلب_بارينس` | `clize.parser.PositionalParameter.help_parens` | دالة |
| `كليز_بارسير_جلب_قيمة_كونفيرتير` | `clize.parser.get_value_converter` | دالة |
| `كليز_بارسير_خيار_باراميتير` | `clize.parser.OptionParameter` | دالة |
| `كليز_بارسير_خيار_باراميتير_اقرأ_ارجومينت` | `clize.parser.OptionParameter.read_argument` | دالة |
| `كليز_بارسير_خيار_باراميتير_جلب_فول_اسم` | `clize.parser.OptionParameter.get_full_name` | دالة |
| `كليز_بارسير_خيار_باراميتير_جلب_كل_ناميس` | `clize.parser.OptionParameter.get_all_names` | دالة |
| `كليز_بارسير_خيار_باراميتير_ضبط_قيمة` | `clize.parser.OptionParameter.set_value` | دالة |
| `كليز_بارسير_خيار_باراميتير_فورمات_ارجومينت` | `clize.parser.OptionParameter.format_argument` | دالة |
| `كليز_بارسير_خيار_باراميتير_فورمات_نوع` | `clize.parser.OptionParameter.format_type` | دالة |
| `كليز_بارسير_صحيح_خيار_باراميتير` | `clize.parser.IntOptionParameter` | دالة |
| `كليز_بارسير_صحيح_خيار_باراميتير_اقرأ_ارجومينت` | `clize.parser.IntOptionParameter.read_argument` | دالة |
| `كليز_بارسير_علم_باراميتير` | `clize.parser.FlagParameter` | دالة |
| `كليز_بارسير_علم_باراميتير_اقرأ_ارجومينت` | `clize.parser.FlagParameter.read_argument` | دالة |
| `كليز_بارسير_علم_باراميتير_فورمات_ارجومينت` | `clize.parser.FlagParameter.format_argument` | دالة |
| `كليز_بارسير_فالباك_كوماند_باراميتير` | `clize.parser.FallbackCommandParameter` | دالة |
| `كليز_بارسير_فالباك_كوماند_باراميتير_اقرأ_ارجومينت` | `clize.parser.FallbackCommandParameter.read_argument` | دالة |
| `كليز_بارسير_فالباك_كوماند_باراميتير_ديسكريبتيون` | `clize.parser.FallbackCommandParameter.description` | دالة |
| `كليز_بارسير_قسّم_صحيح_ريست` | `clize.parser.split_int_rest` | دالة |
| `كليز_بارسير_قيمة_كونفيرتير` | `clize.parser.value_converter` | دالة |
| `كليز_بارسير_كلي_باوند_ارجومينتس` | `clize.parser.CliBoundArguments` | دالة |
| `كليز_بارسير_كلي_باوند_ارجومينتس_بروسيس_ارجومينتس` | `clize.parser.CliBoundArguments.process_arguments` | دالة |
| `كليز_بارسير_كلي_باوند_ارجومينتس_جلب_بيست_جويس` | `clize.parser.CliBoundArguments.get_best_guess` | دالة |
| `كليز_بارسير_كلي_سيجناتور` | `clize.parser.CliSignature` | دالة |
| `كليز_بارسير_كلي_سيجناتور_اقرأ_ارجومينتس` | `clize.parser.CliSignature.read_arguments` | دالة |
| `كليز_بارسير_كلي_سيجناتور_فروم_سيجناتور` | `clize.parser.CliSignature.from_signature` | دالة |
| `كليز_بارسير_كلي_سيجناتور_كونفيرت_باراميتير` | `clize.parser.CliSignature.convert_parameter` | دالة |
| `كليز_بارسير_كليز_انوتاتيونس` | `clize.parser.ClizeAnnotations` | دالة |
| `كليز_بارسير_كليز_انوتاتيونس_جلب_كليز_انوتاتيونس` | `clize.parser.ClizeAnnotations.get_clize_annotations` | دالة |
| `كليز_بارسير_كونفيرت_باك_إلى_بايتات` | `clize.parser.convert_back_to_bytes` | دالة |
| `كليز_بارسير_كونكريت_مسار_كونفيرتير` | `clize.parser.concrete_path_converter` | دالة |
| `كليز_بارسير_مولتي_باراميتير` | `clize.parser.MultiParameter` | دالة |
| `كليز_بارسير_مولتي_باراميتير_ابلي_جينيريك_أعلام` | `clize.parser.MultiParameter.apply_generic_flags` | دالة |
| `كليز_بارسير_مولتي_باراميتير_اقرأ_ارجومينت` | `clize.parser.MultiParameter.read_argument` | دالة |
| `كليز_بارسير_مولتي_باراميتير_جلب_فول_اسم` | `clize.parser.MultiParameter.get_full_name` | دالة |
| `كليز_بارسير_مولتي_باراميتير_جلب_كوليكتيون` | `clize.parser.MultiParameter.get_collection` | دالة |
| `كليز_بارسير_مولتي_باراميتير_ضبط_قيمة` | `clize.parser.MultiParameter.set_value` | دالة |
| `كليز_بارسير_مولتي_باراميتير_ونساتيسفيد` | `clize.parser.MultiParameter.unsatisfied` | دالة |
| `كليز_بارسير_ناميد_باراميتير` | `clize.parser.NamedParameter` | دالة |
| `كليز_بارسير_ناميد_باراميتير_2` | `clize.parser.named_parameter` | دالة |
| `كليز_بارسير_ناميد_باراميتير_الياس_مفتاح` | `clize.parser.NamedParameter.alias_key` | دالة |
| `كليز_بارسير_ناميد_باراميتير_جلب_فول_اسم` | `clize.parser.NamedParameter.get_full_name` | دالة |
| `كليز_بارسير_ناميد_باراميتير_جلب_قيمة` | `clize.parser.NamedParameter.get_value` | دالة |
| `كليز_بارسير_ناميد_باراميتير_جلب_كل_ناميس` | `clize.parser.NamedParameter.get_all_names` | دالة |
| `كليز_بارسير_ناميد_باراميتير_ريديسباتش_شورت_ارج` | `clize.parser.NamedParameter.redispatch_short_arg` | دالة |
| `كليز_بارسير_هل_باراميتير_كونفيرتير` | `clize.parser.is_parameter_converter` | دالة |
| `كليز_بارسير_هل_صحيح` | `clize.parser.is_true` | دالة |
| `كليز_بارسير_هيلبير_باراميتير` | `clize.parser.HelperParameter` | دالة |
| `كليز_بارسير_ونيمبليمينتيد_باراميتير` | `clize.parser.unimplemented_parameter` | دالة |
| `كليز_بارسير_يجنور_كل_ارجومينتس` | `clize.parser.IgnoreAllArguments` | دالة |
| `كليز_بارسير_يجنور_كل_ارجومينتس_اقرأ_ارجومينت` | `clize.parser.IgnoreAllArguments.read_argument` | دالة |
| `كليز_بارسير_يدينتيتي` | `clize.parser.identity` | دالة |
| `كليز_بارسير_يكسترا_بوس_ارجس_باراميتير` | `clize.parser.ExtraPosArgsParameter` | دالة |
| `كليز_بارسير_يكسترا_بوس_ارجس_باراميتير_ابلي_جينيريك_أعلام` | `clize.parser.ExtraPosArgsParameter.apply_generic_flags` | دالة |
| `كليز_بارسير_يكسترا_بوس_ارجس_باراميتير_جلب_كوليكتيون` | `clize.parser.ExtraPosArgsParameter.get_collection` | دالة |
| `كليز_رونير_سوبكوماند_ديسباتشير` | `clize.runner.SubcommandDispatcher` | دالة |
| `كليز_رونير_كلي_كوماندس` | `clize.runner.cli_commands` | دالة |
| `كليز_رونير_كليز` | `clize.runner.Clize` | دالة |
| `كليز_رونير_كليز_اس_هل` | `clize.runner.Clize.as_is` | دالة |
| `كليز_رونير_كليز_اقرأ_كوماندلين` | `clize.runner.Clize.read_commandline` | دالة |
| `كليز_رونير_كليز_باراميتيرس` | `clize.runner.Clize.parameters` | دالة |
| `كليز_رونير_كليز_جلب_كلي` | `clize.runner.Clize.get_cli` | دالة |
| `كليز_رونير_كليز_سيجناتور` | `clize.runner.Clize.signature` | دالة |
| `كليز_رونير_كليز_فونك_سيجناتور` | `clize.runner.Clize.func_signature` | دالة |
| `كليز_رونير_كليز_كيب` | `clize.runner.Clize.keep` | دالة |
| `كليز_رونير_كليز_هيلبير` | `clize.runner.Clize.helper` | دالة |
| `كليز_رونير_مين_مودول_اسم` | `clize.runner.main_module_name` | دالة |
| `كليز_كونفيرتيرس_تاريخ_ووقت` | `clize.converters.datetime` | دالة |
| `كليز_ليجاسي_كليز` | `clize.legacy.clize` | دالة |
| `كليز_ليجاسي_ماك_علم` | `clize.legacy.make_flag` | دالة |
| `كليز_ليجاسي_ماكيفلاج_باراميتير` | `clize.legacy.MakeflagParameter` | دالة |
| `كليز_ليجاسي_ماكيفلاج_باراميتير_جلب_قيمة` | `clize.legacy.MakeflagParameter.get_value` | دالة |
| `كليز_ليجاسي_ماكيفلاج_خيار_باراميتير` | `clize.legacy.MakeflagOptionParameter` | دالة |
| `كليز_ليجاسي_ماكيفلاج_صحيح_خيار_باراميتير` | `clize.legacy.MakeflagIntOptionParameter` | دالة |
| `كليز_ليجاسي_ماكيفلاج_فونك_باراميتير` | `clize.legacy.MakeflagFuncParameter` | دالة |
| `كليز_ليجاسي_ماكيفلاج_فونك_باراميتير_اقرأ_ارجومينت` | `clize.legacy.MakeflagFuncParameter.read_argument` | دالة |
| `كليز_ليجاسي_ماكيفلاج_فونك_باراميتير_نوب` | `clize.legacy.MakeflagFuncParameter.noop` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج` | `clize.help.HelpForAutodetectedDocstring` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج_أضف_دوكسترينج` | `clize.help.HelpForAutodetectedDocstring.add_docstring` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج_أضف_فروم_باراميتير_ساورسيس` | `clize.help.HelpForAutodetectedDocstring.add_from_parameter_sources` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج_أضف_فروم_باراميتيرس` | `clize.help.HelpForAutodetectedDocstring.add_from_parameters` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج_أضف_هيلبستريم` | `clize.help.HelpForAutodetectedDocstring.add_helpstream` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج_بارس_دوكسترينج` | `clize.help.HelpForAutodetectedDocstring.parse_docstring` | دالة |
| `كليز_هيلب_هيلب_فور_اوتوديتيكتيد_دوكسترينج_فروم_سوبجيكت` | `clize.help.HelpForAutodetectedDocstring.from_subject` | دالة |
| `كليز_هيلب_هيلب_فور_باراميتيرس` | `clize.help.HelpForParameters` | دالة |
| `كليز_هيلب_هيلب_فور_باراميتيرس_بلانك_فروم_سيجناتور` | `clize.help.HelpForParameters.blank_from_signature` | دالة |
| `كليز_هيلب_هيلب_فور_باراميتيرس_شو_فول_وساج` | `clize.help.HelpForParameters.show_full_usage` | دالة |
| `كليز_هيلب_هيلب_فور_باراميتيرس_شو_هيلب` | `clize.help.HelpForParameters.show_help` | دالة |
| `كليز_هيلب_هيلب_فور_باراميتيرس_شو_وساج` | `clize.help.HelpForParameters.show_usage` | دالة |
| `كليز_هيلب_هيلب_فور_باراميتيرس_وساجيس` | `clize.help.HelpForParameters.usages` | دالة |
| `كليز_هيلب_هيلب_فور_سفينكس_دوكسترينج` | `clize.help.HelpForSphinxDocstring` | دالة |
| `كليز_هيلب_هيلب_فور_سفينكس_دوكسترينج_أضف_دوكسترينج` | `clize.help.HelpForSphinxDocstring.add_docstring` | دالة |
| `كليز_هيلب_هيلب_فور_سوبكوماندس` | `clize.help.HelpForSubcommands` | دالة |
| `كليز_هيلب_هيلب_فور_سوبكوماندس_شو_فول_وساج` | `clize.help.HelpForSubcommands.show_full_usage` | دالة |
| `كليز_هيلب_هيلب_فور_سوبكوماندس_شو_هيلب` | `clize.help.HelpForSubcommands.show_help` | دالة |
| `كليز_هيلب_هيلب_فور_سوبكوماندس_شو_وساج` | `clize.help.HelpForSubcommands.show_usage` | دالة |
| `كليز_هيلب_هيلب_فور_سوبكوماندس_فروم_سوبجيكت` | `clize.help.HelpForSubcommands.from_subject` | دالة |
| `كليز_هيلب_هيلب_فور_سوبكوماندس_وساجيس` | `clize.help.HelpForSubcommands.usages` | دالة |
| `كليز_هيلب_هيلب_فور_كليز_دوكسترينج` | `clize.help.HelpForClizeDocstring` | دالة |
| `كليز_هيلب_هيلب_فور_كليز_دوكسترينج_أضف_دوكسترينج` | `clize.help.HelpForClizeDocstring.add_docstring` | دالة |
| `كليز_هيلب_هيلب_كلي` | `clize.help.HelpCli` | دالة |
| `كليز_هيلب_هيلب_كلي_بريبار` | `clize.help.HelpCli.prepare` | دالة |
| `كليز_هيلب_هيلب_كلي_جلب_هيلب` | `clize.help.HelpCli.get_help` | دالة |
| `كليز_هيلب_هيلب_كلي_شو` | `clize.help.HelpCli.show` | دالة |
| `كليز_هيلب_هيلب_كلي_شو_فول_وساج` | `clize.help.HelpCli.show_full_usage` | دالة |
| `كليز_هيلب_هيلب_كلي_شو_وساج` | `clize.help.HelpCli.show_usage` | دالة |
| `كليز_هيلب_هيلب_كلي_كلي` | `clize.help.HelpCli.cli` | دالة |
| `كليز_هيلب_هيلب_كلي_وساجيس` | `clize.help.HelpCli.usages` | دالة |
| `كليز_هيلب_هيلبستريم_فروم_يليمينتس` | `clize.help.helpstream_from_elements` | دالة |
| `كليز_هيلب_يليمينتس_فروم_اوتوديتيكتيد_دوكسترينج` | `clize.help.elements_from_autodetected_docstring` | دالة |
| `كليز_هيلب_يليمينتس_فروم_سفينكس_دوكسترينج` | `clize.help.elements_from_sphinx_docstring` | دالة |
| `كليز_هيلب_يليمينتس_فروم_سفينكس_دوكومينت` | `clize.help.elements_from_sphinx_document` | دالة |
| `كليز_هيلب_يليمينتس_فروم_كليز_دوكسترينج` | `clize.help.elements_from_clize_docstring` | دالة |
| `كليز_وتيل_إلى_كيباب_كاس` | `clize.util.to_kebap_case` | دالة |
| `كليز_وتيل_اسم_بي_2_كلي` | `clize.util.name_py2cli` | دالة |
| `كليز_وتيل_اسم_كلي_2_بي` | `clize.util.name_cli2py` | دالة |
| `كليز_وتيل_اسم_نوع_2_كلي` | `clize.util.name_type2cli` | دالة |
| `كليز_وتيل_باوند` | `clize.util.bound` | دالة |
| `كليز_وتيل_بروبيرتي_ونك` | `clize.util.property_once` | دالة |
| `كليز_وتيل_بروسيس_ويدثس` | `clize.util.process_widths` | دالة |
| `كليز_وتيل_جلب_تيرمينال_ويدث` | `clize.util.get_terminal_width` | دالة |
| `كليز_وتيل_سينتينيل` | `clize.util.Sentinel` | دالة |
| `كليز_وتيل_فورماتير` | `clize.util.Formatter` | دالة |
| `كليز_وتيل_فورماتير_ألحق` | `clize.util.Formatter.append` | دالة |
| `كليز_وتيل_فورماتير_ألحق_راو` | `clize.util.Formatter.append_raw` | دالة |
| `كليز_وتيل_فورماتير_جديد_باراجراف` | `clize.util.Formatter.new_paragraph` | دالة |
| `كليز_وتيل_فورماتير_جلب_ويدث` | `clize.util.Formatter.get_width` | دالة |
| `كليز_وتيل_فورماتير_كولومنس` | `clize.util.Formatter.columns` | دالة |
| `كليز_وتيل_فورماتير_كونفيرت_سطر` | `clize.util.Formatter.convert_line` | دالة |
| `كليز_وتيل_فورماتير_مدّد` | `clize.util.Formatter.extend` | دالة |
| `كليز_وتيل_فورماتير_يندينت` | `clize.util.Formatter.indent` | دالة |
| `كليز_وتيل_قاموس_فروم_ناميس` | `clize.util.dict_from_names` | دالة |
| `كليز_وتيل_كلوسيست_خيار` | `clize.util.closest_option` | دالة |
| `كليز_وتيل_كومبوت_سيميلاريتي` | `clize.util.compute_similarity` | دالة |
| `كليز_وتيل_ميب_تكرار` | `clize.util.maybe_iter` | دالة |
| `كليز_يرورس_ارجس_قبل_التيرنات_كوماند` | `clize.errors.ArgsBeforeAlternateCommand` | دالة |
| `كليز_يرورس_ارجومينت_خطأ` | `clize.errors.ArgumentError` | دالة |
| `كليز_يرورس_باد_ارجومينت_فورمات` | `clize.errors.BadArgumentFormat` | دالة |
| `كليز_يرورس_تو_كثير_ارجومينتس` | `clize.errors.TooManyArguments` | دالة |
| `كليز_يرورس_تو_كثير_قيم` | `clize.errors.TooManyValues` | دالة |
| `كليز_يرورس_دوبليكات_ناميد_ارجومينت` | `clize.errors.DuplicateNamedArgument` | دالة |
| `كليز_يرورس_ضبط_خطأ_كونتيكست` | `clize.errors.SetErrorContext` | دالة |
| `كليز_يرورس_كلي_قيمة_خطأ` | `clize.errors.CliValueError` | دالة |
| `كليز_يرورس_ميسينج_ريكويريد_ارجومينتس` | `clize.errors.MissingRequiredArguments` | دالة |
| `كليز_يرورس_ميسينج_قيمة` | `clize.errors.MissingValue` | دالة |
| `كليز_يرورس_نوت_يناوغ_قيم` | `clize.errors.NotEnoughValues` | دالة |
| `كليز_يرورس_وسير_خطأ` | `clize.errors.UserError` | دالة |
| `كليز_يرورس_وسير_خطأ_بريفيكس_ويث_بنام` | `clize.errors.UserError.prefix_with_pname` | دالة |
| `كليز_يرورس_وسير_خطأ_جلب_بنام` | `clize.errors.UserError.get_pname` | دالة |
| `كليز_يرورس_ونكنون_خيار` | `clize.errors.UnknownOption` | دالة |
| `كليز_هيلب_LABEL_ALT` | `clize.help.LABEL_ALT` | ثابت |
| `كليز_هيلب_LABEL_OPT` | `clize.help.LABEL_OPT` | ثابت |
| `كليز_هيلب_LABEL_POS` | `clize.help.LABEL_POS` | ثابت |

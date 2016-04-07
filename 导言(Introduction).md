# About Internationalization and Localization
# 关于国际化和本地化
>Note: This document was previously titled _Internationalization Programming Topics_.

>注意：本条之前以国际化编程为题

Localization is the process of translating your app into multiple languages. But before you can localize your app, you internationalize it. Internationalization is the process of making your app able to adapt to different languages, regions, and cultures. Because a single language can be used in multiple parts of the world, your app should adapt to the regional and cultural conventions of where a person resides. An internationalized app appears as if it is a native app in all the languages and regions it supports.

本土化是将你的应用转换到多语言化的过程。但是在你本土化你的应用之前，你需要让它国际化。本土化是使你的应用适应不同语言、地区和文化的过程。因为在世界上的大部分地区仅仅只有一种语言能被使用，你的应用应该适应当地居民的地区和文化习俗。一个国际化了的应用在所有它支持的语言和地区应像一个本地应用一样好用。

The App Store is available in over 150 different countries, and internationalizing your app is the first step to reach this global market. Using iTunes Connect, you specify whether your app is available in all territories or specific territories. Then you customize your app for each target market that you want to support. Users in other countries want to use your app in a language they understand and see dates, times, and numbers in familiar, regional formats.
    
苹果的应用商店在超过150个不同的国家都是可使用的，所以国际化你的应用是占领这个全球市场的第一步。使用iTunes Connect服务，你可以具体说明你的应用是否在所有的地区或特殊的地区可用。然后你可以为你想支持的每个目标市场定做你的应用。在其他国家的用户想在他们能理解语言并在熟悉的日期、时间和数字格式的环境下使用你的应用。

 ![Internationalization](https://raw.githubusercontent.com/yuangan/Internationalization-and-Localization-Guide/master/internationalization_intro_2x.png)

###  At a Glance
### 概况
Xcode supports incremental localization of your project. First you internationalize your user interface and code during development. Then you test your app using pseudolocalizations and different region settings. When you are ready to localize your app, you export the localizable text using standard file formats and submit them to a localization team for translation into multiple languages. While you are waiting for these translations, you can continue developing your app and perform additional localization steps yourself—perhaps add language-specific audio and image files to your project. Then import the localizations into your project and thoroughly test your app in each supported language and region. During the next iteration of your app, you only translate changes and add additional languages.

Xcode支持你的项目递增的本地化。首先，在开发过程中你需要国际化你的用户界面和代码。然后你需要使用伪本土化和不同的区域背景去测试你的应用。当你准备本土化你的应用时，你需要使用标准文件格式输出本地化的文本并且提交给一个本土化团队将其翻译成多国语言。在翻译的过程中，你可以继续开发你的应用并做额外的本土化步骤，比如（很可能是你自己）增加特定语言的声音和图像文件到你的工程中。然后导入本土化文本到你的工程中并在每种支持的语言和区域彻底测试你的应用。在你的应用下一个版本中，你只需要翻译改变的内容并增加更多的相关语言的文本。

 ![Localization](https://raw.githubusercontent.com/yuangan/Internationalization-and-Localization-Guide/master/localization_process_2x.png)

###Learn About Language and Region Settings
###有关语言和地区设置的学习

Start by familiarizing yourself with the language and region settings available to the user.

通过了解对用户提供的语言和区域设置开始。

>Related Chapter: Reviewing Language and Region Settings

>相关章节：审查语言和地区设置

###Internationalize Your App
###国际化你的应用
Prepare your app for localization by separating language and locale differences from the rest of your user interface and code.
•Use base internationalization to separate user-facing text from your .storyboard and .xib files.

•In Interface Builder, use Auto Layout so views adjust to the localized text.

•Separate other user-facing text from your code.

•Use standard APIs to handle the complexity of different writing systems and locale formats.

•Adhere to the user’s settings when formatting, sorting, searching, and parsing data.

•If the app supports right-to-left languages, mirror the user interface and change the text direction as needed.

可能你的应用通过从用户界面和代码的其余部分区分语言和语言环境的差异来实现本土化。

•使用Base Internationalization从你的.storyboard和.xib文件中分离出面向用户的文本。

•在界面开发过程中使用自动布局，那么视图会适应本土化的文本。

•从你的代码中分离出其他面向用户的文本。

•使用标准APIs去处理各种复杂的书写系统和本土格式。

•在格式化、排序、搜索和解析数据时坚持用户的设置。

•如果这个应用支持从右到左的语言习惯，根据需要镜化用户界面并改变文本方向。

>Related Chapter: Internationalizing the User Interface, Internationalizing Your Code, Formatting Data Using the Locale Settings, Supporting Right-to-Left Languages

>相关章节：国际化用户界面，国际化你的代码，使用本地设置格式化数据，支持从右向左的语言

###Localize Your App
###本土化你的应用
Export and import the localizations using standard file formats.

•Lock views in the user interface.

•Export the localizations.

•Submit the exported files to translators.

•Import the localization files and confirm the changes.

•Perform additional localization steps yourself.

Xcode doesn’t translate text for you. For links to third-party localization vendors, see Build Apps for the World.

使用标准文件格式导入和导出本地化。

•在用户界面锁定视图。

•导出本地化文件。

•将导出的文件提交给翻译员。

•导入本地化文件并验证改变的地方。

•自己执行额外本地化步骤。

Xcode不为你翻译文本。链接到第三方本土化供应商，领会为世界开发应用。


>Related Chapter: Localizing Your App

>相关章节：本地化你的应用

###Test Your App
###测试你的应用
Test your internationalized app, using a variety of techniques, during development and after localization.

Before you localize your app:

•In Interface Builder, preview the user interface using pseudolanguages.

•Run the app using different pseudolanguages.

在开发和本地化后使用各种各样的方式测试你国际化之后的应用。

在你本地化你的应用之前:

•在开发者界面，使用伪语言预览用户界面。

•使用不同的伪语言运行应用

After you import localizations:

•In Interface Builder, preview the localizations.

•Run the app with options that detect non-localized text.

•Run the app using all supported languages and regions.

•Ask native-language speakers to test the app. 

在你导入本地化文件后：

•在开发者界面，预览本地化效果。

•选择查看非本地化的文本运行应用

•利用所有支持的语言和地区运行应用

•请求本地语言使用者测试你的应用

>Related Chapter: Internationalizing the User Interface, Testing Your Internationalized App

>相关章节：国际化用户界面，测试你国际化后的应用

###See Also
###另请参阅
The following documents provide more information about related topics:

•Xcode Overview describes Xcode features and contains links to other Xcode books.

•Data Formatting Guide describes how to present and interpret calendrical and numerical data according to the user’s region settings.

•Date and Time Programming Guide describes how to manage dates and times according to different calendars and time zones in use around the world.

•Internationalization and Localization for OS X provides code samples that illustrate internationalization and localization techniques and APIs.


Before you submit your localized app to the App Store or Mac App Store, add territories and localize your metadata using iTunes Connect:

•Viewing and Changing Your App’s Metadata in iTunes Connect Developer Guide

•Displaying on the Store in More Than One Language (Optional) in iTunes Connect Developer Guide

下列文本提供了相关主题的更多信息：

•Xcode Overview 描述了Xcode的特性并包含其他Xcode参考资料的链接。

•Data Formatting Guide 描述了如何根据用户的地区设置展现和解释日历和数值数据

•Date and Time Programming Guide 描述了如何在全世界根据不同的日历和使用时间区域管理日期和时间

•Internationalization and Localization for OS X 提供了解释国际化和本地化方法及APIs的代码样例

在你上传你本土化后的应用到应用商店或Mac应用商店之前，使用iTunes连接增加你的领土和元数据的本地化：

•Viewing and Changing Your App’s Metadata in iTunes Connect Developer Guide

•Displaying on the Store in More Than One Language (Optional) in iTunes Connect Developer Guide

                         [next](https://github.com/yuangan/Internationalization-and-Localization-Guide/wiki/%E5%AE%A1%E6%9F%A5%E8%AF%AD%E8%A8%80%E5%92%8C%E5%9C%B0%E5%8C%BA%E8%AE%BE%E7%BD%AE(Reviewing-Language-and-Region-Settings))
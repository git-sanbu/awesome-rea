# Windows कैलकुलेटर में प्रतिशत की गणना

[← सभी मामलों पर वापस जाएँ](../../README.hi.md) · आधिकारिक शोकेस

[English](../windows-calculator-percent.md) · [简体中文](../zh-CN/windows-calculator-percent.md) · [繁體中文](../zh-TW/windows-calculator-percent.md) · [日本語](../ja/windows-calculator-percent.md) · [한국어](../ko/windows-calculator-percent.md) · [Español](../es/windows-calculator-percent.md) · [Français](../fr/windows-calculator-percent.md) · [Deutsch](../de/windows-calculator-percent.md) · [Português (Brasil)](../pt-BR/windows-calculator-percent.md) · [Русский](../ru/windows-calculator-percent.md) · [العربية](../ar/windows-calculator-percent.md) · [हिन्दी](../hi/windows-calculator-percent.md)

यह संस्करण संपादकीय अंग्रेजी संस्करण से मशीन-अनुवादित है। मूल उद्धरण उनकी स्रोत भाषा में रहते हैं। जब शब्दांकन अस्पष्ट हो, तो अंग्रेजी और संबंधित स्रोतों से परामर्श लें।

- **लेखक / श्रेय:** REA (morluto/rea)
- **स्रोत समीक्षा दिनांक:** 2026-12-23
- **स्थिति की समीक्षा करें:** सूत्रों की समीक्षा की गई; लेखक परीक्षण स्वतंत्र रूप से दोबारा नहीं चलाए गए।
- **लक्ष्य:** Windows Calculator 11.2508.4.0 (x64), CalcViewModel.dll

## सवाल

ऑपरेटर बदलने पर % की गणना क्यों बदलती है?

## REA ने क्या किया

विश्लेषक ने फ़ंक्शन खोजा और REA 4.1.0 ने निर्देश और छद्म कोड दिए।

## लेखक-रिपोर्ट किए गए परिणाम

गुणा और भाग में x/100 और जोड़ में पिछले मान का x% लिया जाता है। Microsoft के परीक्षणों में अपेक्षित परिणाम 6 × 6% = 0.36 और 50 + 20% = 60 हैं।

## सीमाएँ और असत्यापित दावे

बिल्ड का कमिट अज्ञात है। टीम ने परीक्षण केवल पढ़े और GUI इनपुट की पुष्टि नहीं कर सकी।

## क्या सीखना है

स्रोत कोड में ऑपरेटर आईडी मिलाएँ।

## स्रोत में REA उपयोग साक्ष्य

अंश स्वरूपण सरलीकृत किया गया है. संपूर्ण संदर्भ के लिए मूल स्रोत पढ़ें।

> REA supplied pseudocode, original instructions, calls and references.

## मूल स्रोत

- [प्राथमिक स्रोत/पिन किए गए साक्ष्य](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#windows-calculator)
- [प्रोजेक्ट/डेमो](https://rea.tools/)
- [अतिरिक्त स्रोत 1](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/Header%20Files/CCommand.h)
- [अतिरिक्त स्रोत 2](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalcManager/CEngine/scifunc.cpp#L98-L111)
- [अतिरिक्त स्रोत 3](https://github.com/microsoft/calculator/blob/d125246a4e19842ce1332e6c7839cf0e110027d8/src/CalculatorUnitTests/CalculatorManagerTest.cpp#L350-L370)

स्वतंत्र संपादकीय सारांश. इसका श्रेय मूल लेखकों को जाता है। लक्ष्य सॉफ़्टवेयर, इंस्टॉलर और पूर्ण डिकंपाइलर आउटपुट यहां पुनर्वितरित नहीं किए गए हैं।

<!-- कैटलॉग डेटा से उत्पन्न; इस नोट को अद्यतन करने के लिए डेटा फ़ाइलों को संपादित करें। -->

# वेब संस्करण में डायनासोर की गति

[← सभी मामलों पर वापस जाएँ](../../README.hi.md) · आधिकारिक शोकेस

[English](../dino-speed.md) · [简体中文](../zh-CN/dino-speed.md) · [繁體中文](../zh-TW/dino-speed.md) · [日本語](../ja/dino-speed.md) · [한국어](../ko/dino-speed.md) · [Español](../es/dino-speed.md) · [Français](../fr/dino-speed.md) · [Deutsch](../de/dino-speed.md) · [Português (Brasil)](../pt-BR/dino-speed.md) · [Русский](../ru/dino-speed.md) · [العربية](../ar/dino-speed.md) · [हिन्दी](../hi/dino-speed.md)

यह संस्करण संपादकीय अंग्रेजी संस्करण से मशीन-अनुवादित है। मूल उद्धरण उनकी स्रोत भाषा में रहते हैं। जब शब्दांकन अस्पष्ट हो, तो अंग्रेजी और संबंधित स्रोतों से परामर्श लें।

- **लेखक / श्रेय:** REA (morluto/rea)
- **स्रोत समीक्षा दिनांक:** 2026-12-23
- **स्थिति की समीक्षा करें:** सूत्रों की समीक्षा की गई; लेखक परीक्षण स्वतंत्र रूप से दोबारा नहीं चलाए गए।
- **लक्ष्य:** wayou/t-rex-runner (HTTP, Chrome 150.0.7871.124)

## सवाल

क्या गति 13 से ऊपर जा सकती है?

## REA ने क्या किया

REA 4.1.0 ने चल रहे HTTP पेज से index.js पढ़ा।

## लेखक-रिपोर्ट किए गए परिणाम

शुरुआती गति 6 है। टक्कर न होने और गति 13 से कम होने पर हर अपडेट में 0.001 जुड़ता है। Playwright से अलग माप में 10,000 अपडेट के बाद गति लगभग 13.001 थी।

## सीमाएँ और असत्यापित दावे

केवल wayou के वेब संस्करण की गति का नियम दोबारा बनाया गया। chrome://dino/ का अध्ययन नहीं हुआ।

## क्या सीखना है

देखें कि तुलना बढ़ोतरी से पहले होती है या नहीं।

## स्रोत में REA उपयोग साक्ष्य

अंश स्वरूपण सरलीकृत किया गया है. संपूर्ण संदर्भ के लिए मूल स्रोत पढ़ें।

> REA inspected the HTTP page
<https://wayou.github.io/t-rex-runner/> in an owned Chrome 150.0.7871.124
session through a loopback debugging connection.

## मूल स्रोत

- [प्राथमिक स्रोत/पिन किए गए साक्ष्य](https://github.com/morluto/rea/blob/1b9528dabe6b4bf7c3cfa27035b1f37867e65840/website/evidence/calculator-and-dino.md#dinosaur-speed)
- [प्रोजेक्ट/डेमो](https://rea.tools/examples/dino-lab/)
- [अतिरिक्त स्रोत 1](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L106-L135)
- [अतिरिक्त स्रोत 2](https://github.com/wayou/t-rex-runner/blob/5455bfa408ec6b707c7300ff194b7390733a766d/index.js#L565-L571)

स्वतंत्र संपादकीय सारांश. इसका श्रेय मूल लेखकों को जाता है। लक्ष्य सॉफ़्टवेयर, इंस्टॉलर और पूर्ण डिकंपाइलर आउटपुट यहां पुनर्वितरित नहीं किए गए हैं।

<!-- कैटलॉग डेटा से उत्पन्न; इस नोट को अद्यतन करने के लिए डेटा फ़ाइलों को संपादित करें। -->

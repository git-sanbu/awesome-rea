# Sonic 1 के वेब पोर्ट में REA कनेक्शन की जाँच

[← सभी मामलों पर वापस जाएँ](../../README.hi.md) · खेल

[English](../sonic1-web-recomp.md) · [简体中文](../zh-CN/sonic1-web-recomp.md) · [繁體中文](../zh-TW/sonic1-web-recomp.md) · [日本語](../ja/sonic1-web-recomp.md) · [한국어](../ko/sonic1-web-recomp.md) · [Español](../es/sonic1-web-recomp.md) · [Français](../fr/sonic1-web-recomp.md) · [Deutsch](../de/sonic1-web-recomp.md) · [Português (Brasil)](../pt-BR/sonic1-web-recomp.md) · [Русский](../ru/sonic1-web-recomp.md) · [العربية](../ar/sonic1-web-recomp.md) · [हिन्दी](../hi/sonic1-web-recomp.md)

यह संस्करण संपादकीय अंग्रेजी संस्करण से मशीन-अनुवादित है। मूल उद्धरण उनकी स्रोत भाषा में रहते हैं। जब शब्दांकन अस्पष्ट हो, तो अंग्रेजी और संबंधित स्रोतों से परामर्श लें।

- **लेखक / श्रेय:** lochesystem
- **स्रोत समीक्षा दिनांक:** 2026-12-06
- **स्थिति की समीक्षा करें:** सूत्रों की समीक्षा की गई; लेखक परीक्षण स्वतंत्र रूप से दोबारा नहीं चलाए गए।
- **लक्ष्य:** Mega Drive और Genesis के लिए Sonic the Hedgehog

## सवाल

Sonic 1 को ब्राउज़र में लाने के लिए क्या REA, Ghidra से जुड़ सकता है?

## REA ने क्या किया

लेखक ने REA 7.0.0 को परखा। MCP जाँच में सभी 274 अपेक्षित टूल मिले। होस्ट ने Ghidra ब्रिज के लिए स्थानीय Unix सॉकेट बनाने की अनुमति नहीं दी।

## लेखक-रिपोर्ट किए गए परिणाम

प्रोजेक्ट ने जाँच के नतीजे और ब्राउज़र प्रोटोटाइप प्रकाशित किए। लेखक ने सीधे Ghidra में ROM की जाँच की और Unicorn से चुनिंदा रूटीन की तुलना की।

## सीमाएँ और असत्यापित दावे

टेस्ट होस्ट पर REA का नेटिव कनेक्शन विफल रहा। तुलना में चुनिंदा रूटीन शामिल थे। कैटलॉग में प्रकाशित साक्ष्य की समीक्षा की गई।

## क्या सीखना है

MCP की उपलब्धता, नेटिव कनेक्शन का नतीजा और रूटीन के सत्यापन को अलग-अलग दर्ज करें।

## स्रोत में REA उपयोग साक्ष्य

अंश स्वरूपण सरलीकृत किया गया है. संपूर्ण संदर्भ के लिए मूल स्रोत पढ़ें।

> O REA 7.0.0 foi instalado e seu transporte MCP foi testado neste ambiente.

## मूल स्रोत

- [प्राथमिक स्रोत/पिन किए गए साक्ष्य](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/README.md#rea)
- [प्रोजेक्ट/डेमो](https://github.com/lochesystem/sonic1-web-recomp)
- [अतिरिक्त स्रोत 1](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/evidence/rea-status.json)
- [अतिरिक्त स्रोत 2](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/GHIDRA.md)
- [अतिरिक्त स्रोत 3](https://github.com/lochesystem/sonic1-web-recomp/blob/9c6e08bd711ff576797c142a417546c7a5129085/docs/CALCSINE.md)

स्वतंत्र संपादकीय सारांश. इसका श्रेय मूल लेखकों को जाता है। लक्ष्य सॉफ़्टवेयर, इंस्टॉलर और पूर्ण डिकंपाइलर आउटपुट यहां पुनर्वितरित नहीं किए गए हैं।

<!-- कैटलॉग डेटा से उत्पन्न; इस नोट को अद्यतन करने के लिए डेटा फ़ाइलों को संपादित करें। -->

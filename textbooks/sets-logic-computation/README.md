# सेट, लॉजिक, कंप्यूटेशन

[![सेट, लॉजिक, कंप्यूटेशन](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/slc-hi-bolchal.png)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/slc-screen-hi-bolchal.pdf)

मेटालॉजिक का एक खुला परिचय। यह रिचर्ड ज़ाक की किताब _[Sets, Logic, Computation](https://slc.openlogicproject.org/)_ है, बोलचाल की हिंदी में।

मेटालॉजिक की पहली किताब: सेट, फंक्शन और रिलेशन; फर्स्ट-ऑर्डर लॉजिक और उसके दो सिस्टम, सीक्वेंट कैलकुलस और नेचुरल डिडक्शन; कंप्लीटनेस और कॉम्पैक्टनेस की थ्योरम; और ट्यूरिंग मशीनें, जिनसे दिखता है कि कुछ सवालों का जवाब कोई मशीन कभी नहीं दे सकती।

- [स्क्रीन पर पढ़ने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/slc-screen-hi-bolchal.pdf)
- [छापने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/slc-print-hi-bolchal.pdf), और उसका [कवर (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/slc-print-cover-hi-bolchal.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/slc-hi-bolchal.epub)

इस फोल्डर में सिर्फ वे फाइलें हैं जो इसी किताब की हैं। अध्याय [बोलचाल की हिंदी वाले Open Logic Text](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal) से आते हैं।

## PDF खुद बनाना

आपको चाहिए TeX Live, [OpenLogic](https://github.com/OpenLogicProject/OpenLogic), और उसकी तस्वीरें:

```sh
git clone https://github.com/OpenLogicProject/OpenLogic.git
cd OpenLogic/assets
git clone https://github.com/OpenLogicProject/portraits.git
git clone https://github.com/OpenLogicProject/photos.git
cd ../locale
git clone https://github.com/KokunoYumeto/OpenLogic-hi-bolchal.git hi-bolchal
cd hi-bolchal/textbooks/sets-logic-computation
latexmk -r ../../latexmkrc slc-screen.tex
```

`slc-screen.tex` से स्क्रीन वाली रंगीन किताब बनती है, `slc-print.tex` से छपाई वाली काली-सफेद किताब।

अनुवाद AI ने किया है, और किसी इंसान ने इसे जाँचा नहीं है। किसने क्या किया, यह [मुख्य पेज](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal) पर लिखा है।

लाइसेंस: [क्रिएटिव कॉमन्स एट्रिब्यूशन 4.0 इंटरनेशनल](https://creativecommons.org/licenses/by/4.0/deed.hi)। अंग्रेज़ी किताब पर भी यही लाइसेंस है। कवर और किताब के अंदर के चित्र [मैथ्यू लीडबीटर](http://mattleadbeater.com) ने बनाए हैं (CC BY-NC 4.0); फोटो की अपनी शर्तें हैं, जो किताब के आखिर में लिखी हैं।

---
title: 'सेट, लॉजिक, कंप्यूटेशन: मेटालॉजिक का एक खुला परिचय'
lang: hi
author:
- Richard Zach
- Open Logic Project
description: |
  रिचर्ड ज़ाक की किताब Sets, Logic, Computation, बोलचाल की हिंदी में। अनुवाद AI ने किया है। मेटालॉजिक की पहली किताब: सेट, फंक्शन और रिलेशन; फर्स्ट-ऑर्डर लॉजिक और उसके दो सिस्टम, सीक्वेंट कैलकुलस और नेचुरल डिडक्शन; कंप्लीटनेस और कॉम्पैक्टनेस की थ्योरम; और ट्यूरिंग मशीनें, जिनसे दिखता है कि कुछ सवालों का जवाब कोई मशीन कभी नहीं दे सकती।
---

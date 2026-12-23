# आगे का लॉजिक

[![आगे का लॉजिक](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/il-hi-bolchal.png)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/il-screen-hi-bolchal.pdf)

एक खुला परिचय। यह माइकल हैलेट और रिचर्ड ज़ाक की किताब _[Intermediate Logic](https://builds.openlogicproject.org/textbooks/intermediate-logic/)_ है, बोलचाल की हिंदी में।

सेटों और फर्स्ट-ऑर्डर लॉजिक से शुरू होकर कंप्लीटनेस थ्योरम तक, और वहाँ से ग्योडेल की इनकंप्लीटनेस थ्योरमों, टार्स्की और लोब की थ्योरमों और अंकगणित के नॉन-स्टैंडर्ड मॉडलों तक जाने वाली किताब।

- [स्क्रीन पर पढ़ने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/il-screen-hi-bolchal.pdf)
- [छापने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/il-print-hi-bolchal.pdf), और उसका [कवर (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/il-print-cover-hi-bolchal.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/il-hi-bolchal.epub)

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
cd hi-bolchal/textbooks/intermediate-logic
latexmk -r ../../latexmkrc il-screen.tex
```

`il-screen.tex` से स्क्रीन वाली रंगीन किताब बनती है, `il-print.tex` से छपाई वाली काली-सफेद किताब।

अनुवाद AI ने किया है, और किसी इंसान ने इसे जाँचा नहीं है। किसने क्या किया, यह [मुख्य पेज](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal) पर लिखा है।

लाइसेंस: [क्रिएटिव कॉमन्स एट्रिब्यूशन 4.0 इंटरनेशनल](https://creativecommons.org/licenses/by/4.0/deed.hi)। अंग्रेज़ी किताब पर भी यही लाइसेंस है। कवर और किताब के अंदर के चित्र [मैथ्यू लीडबीटर](http://mattleadbeater.com) ने बनाए हैं (CC BY-NC 4.0); फोटो की अपनी शर्तें हैं, जो किताब के आखिर में लिखी हैं।

---
title: 'आगे का लॉजिक: एक खुला परिचय'
lang: hi
author:
- Michael Hallett
- Richard Zach
- Open Logic Project
description: |
  माइकल हैलेट और रिचर्ड ज़ाक की किताब Intermediate Logic, बोलचाल की हिंदी में। अनुवाद AI ने किया है। सेटों और फर्स्ट-ऑर्डर लॉजिक से शुरू होकर कंप्लीटनेस थ्योरम तक, और वहाँ से ग्योडेल की इनकंप्लीटनेस थ्योरमों, टार्स्की और लोब की थ्योरमों और अंकगणित के नॉन-स्टैंडर्ड मॉडलों तक जाने वाली किताब।
---

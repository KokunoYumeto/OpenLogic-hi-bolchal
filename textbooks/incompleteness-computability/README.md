# इनकंप्लीटनेस और कंप्यूटेबिलिटी

ग्योडेल की थ्योरमों का एक खुला परिचय. यह रिचर्ड ज़ाक की किताब _[Incompleteness and Computability](https://ic.openlogicproject.org/)_ है, बोलचाल की हिंदी में।

ग्योडेल की इनकंप्लीटनेस थ्योरमों और कंप्यूटेबिलिटी की किताब: रिकर्सिव फंक्शन; फॉर्मूलों और डेरिवेशनों को नंबरों में कैसे बदलें; पहली और दूसरी इनकंप्लीटनेस थ्योरम; रॉसर, लोब और टार्स्की की थ्योरमें; अंकगणित के मॉडल; सेकंड-ऑर्डर लॉजिक और लैम्ब्डा कैलकुलस।

- [स्क्रीन पर पढ़ने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/ic-screen-hi-bolchal.pdf)
- [छापने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/ic-print-hi-bolchal.pdf), और उसका [कवर (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/ic-print-cover-hi-bolchal.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/ic-hi-bolchal.epub)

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
cd hi-bolchal/textbooks/incompleteness-computability
latexmk -r ../../latexmkrc ic-screen.tex
```

`ic-screen.tex` से स्क्रीन वाली रंगीन किताब बनती है, `ic-print.tex` से छपाई वाली काली-सफेद किताब।

अनुवाद AI ने किया है, और किसी इंसान ने इसे जाँचा नहीं है। किसने क्या किया, यह [मुख्य पेज](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal) पर लिखा है।

लाइसेंस: [क्रिएटिव कॉमन्स एट्रिब्यूशन 4.0 इंटरनेशनल](https://creativecommons.org/licenses/by/4.0/deed.hi)।

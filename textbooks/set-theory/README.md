# सेट थ्योरी

एक खुला परिचय. यह टिम बटन की किताब _[Set Theory](https://st.openlogicproject.org/)_ है, बोलचाल की हिंदी में।

सेट थ्योरी को उसके एक्सियमों से कदम-दर-कदम खड़ा करने वाली किताब: सीधे-सादे सेटों से ZFC तक, ऑर्डिनल, कार्डिनल और चुनने के एक्सियम के साथ। हर एक्सियम पर यह किताब पूछती है कि हम इसे मानें तो क्यों मानें।

- [स्क्रीन पर पढ़ने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/settheory-screen-hi-bolchal.pdf)
- [छापने के लिए (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/settheory-print-hi-bolchal.pdf), और उसका [कवर (PDF)](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/settheory-print-cover-hi-bolchal.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal/releases/latest/download/settheory-hi-bolchal.epub)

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
cd hi-bolchal/textbooks/set-theory
latexmk -r ../../latexmkrc settheory-screen.tex
```

`settheory-screen.tex` से स्क्रीन वाली रंगीन किताब बनती है, `settheory-print.tex` से छपाई वाली काली-सफेद किताब।

अनुवाद AI ने किया है, और किसी इंसान ने इसे जाँचा नहीं है। किसने क्या किया, यह [मुख्य पेज](https://github.com/KokunoYumeto/OpenLogic-hi-bolchal) पर लिखा है।

लाइसेंस: [क्रिएटिव कॉमन्स एट्रिब्यूशन 4.0 इंटरनेशनल](https://creativecommons.org/licenses/by/4.0/deed.hi)।

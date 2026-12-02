Bluetooth Weight Transfer — Android Project

यह एक ही Android ऐप है जिसे दोनों मोबाइल में इंस्टॉल किया जा सकता है।
एक मोबाइल पर RECEIVER शुरू करें। दूसरे मोबाइल में Pair सूची Refresh करके
पहले मोबाइल को चुनें और CONNECT करें। फिर वजन लिखकर SEND करें।

जरूरी:
1. दोनों Android मोबाइल में Bluetooth चालू करें।
2. Android Settings > Bluetooth में दोनों मोबाइल Pair करें।
3. Receiver मोबाइल पर ऐप खोलकर RECEIVER शुरू करें।
4. Sender मोबाइल पर सूची Refresh करें, Receiver मोबाइल चुनें और CONNECT करें।
5. वजन जैसे 25.500 लिखकर SEND करें।

यह ऐप Bluetooth Classic RFCOMM/SPP का उपयोग करता है। वजन मशीन से डेटा नहीं पढ़ता;
वजन मैन्युअल दर्ज किया जाता है।

APK बनाने के लिए:
- कंप्यूटर पर Android Studio स्थापित करें।
- इस ZIP को Extract करके Android Studio में Open करें।
- Gradle Sync पूरा होने दें (JDK 17 आवश्यक)।
- Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
- APK: app/build/outputs/apk/debug/app-debug.apk

सीमा:
यह स्रोत प्रोजेक्ट है, पहले से compiled APK नहीं। इसे वास्तविक दोनों फोन पर
जाँचकर ही वितरण/काम में उपयोग करें। इस runtime में Android SDK/Gradle build
नहीं चलाया गया, इसलिए APK compilation की पुष्टि नहीं की गई है।

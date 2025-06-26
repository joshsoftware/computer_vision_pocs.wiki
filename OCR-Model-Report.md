# OCR Model Report

This report contains test results of various OCR models.

---

## Tesseract

### Input: English Text 
![englishNews](https://github.com/user-attachments/assets/811229e1-d651-4f84-a10b-5ed23fba5b30)

### Result:

Three die in two separate
incidents in Hazaribagh

Press Trust of India
ietters@hindustantimes com

HAZARIBAGH: Three persons
died in two separate incidents in
Jharkhand's Hazaribagh district,
police said on Wednesday.

‘The first incident took place at
Jawahar Valley und   er Barhi
police station limits when a car
fell into Tilaiya damon Tuesday
night, killing the driver and
another person.

"The car was pulled out ofthe
reservoir around I am on
Wednesday, and both bodies
‘were recovered. An investigation

inthis connection is underway,”
Hazaribagh SP Arvind Kumar
Singh said.

In another incident, the body
of 28-year-old man was found
floating in Lotwa dam under
Ichak police station limits on
Wednesday morning.

‘The man, identified as Vishal,
had gone to takea bath in Lotwa
dam reservoir under Ichak
police station limits and
drowned, police said.

The SP said the body was
handed over to his family mem-
bers after post-mortem exami-
nation at Sheikh Bhikhari Medi-
cal College and Hospital.


**Remark:** Some words are concatenated and some extra commas are also seen. All the mismatched texts are highlighted in bold.

---

### Input: Marathi Text Image
![marathi](https://github.com/user-attachments/assets/9c18739e-8bc3-4c99-9bd8-5d176b213601)


### Result:

इस्लामाबाद: भारताने ऑपरेझञन 'सिंदूर' अंतर्गत पाकिस्तान आणि पाकव्याप्त काइमीरमधील
दहशतवादी तळ उद्‌ध्वस्त केले. यात जैश-ए-मोहम्मदच्या मुख्यालयाचाही समावेञा होता. भारतीय
सैन्याच्या एअर स्ट्राईकमध्ये जैशचे मुख्यालय पूर्णपणे नष्ट झाले. या हल्ल्यात 100 पेक्षा जास्त
दहशतवादी मारले गेले. पाकिस्तानचे पंतप्रधान शहबाज शरीफ यांनी हल्ल्यात मारल्या गेलेल्या
नागरिकांच्या कुटुंबीयांना 1 कोटी रुपये (10 मिलियन 1९२) नुकसान भरपाई देण्याची घोषणा केली
आहे. जैश-ए-मोहम्मदचा म्होरक्या मसूद अजहरचे 14 नातेवाईक मारले गेले. त्यामुळे मसूद अजहरला
14 कोटी रुपयांची भरपाई मिळण्याची शक्‍यता आहे.

भारताने 6-7 मे च्या दरम्यान पाकिस्तानच्या पंजाब प्रांतातील बहावलपूरमध्ये जैश-ए-मोहम्मदच्या
मुख्यालयासह अनेक दहशतवादी तळांवर हल्ला केला. यात जामिया मस्जिद सुभान अल्लाह पूर्णपणे
उद्‌ध्वस्त झाली. भारतीय अधिकाऱ्यांच्या माहितीनुसार, हल्ले फक्त दहशतवादी तळांपुरतेच मर्यादित
होते. शहबाज सरकारने नुकसान भरपाई वेगवेगळ्या श्रेणींमध्ये विभागली आहे. पंतप्रधान
कार्यालयाच्या प्रेस रिलीजनुसार, पंतप्रधान शाहबाज झरीफ यांनी ही मदत 'मारका-ए-हक'
अभियानाचा भाग असल्याचे म्हटले आहे. त्यांनी मारल्या गेलेल्या लोकांच्या कुटुंबीयांना आणि सुरक्षा
दलांसाठी नुकसान भरपाईची घोषणा केली आहे.


**Remark:** Some word spellings are mismatched.

---

## 2. GPT-4o

To run the GPT-4o model, we require a **GPT Plus** subscription.

---

## 3. I2L-NOPOOL

### Input Image:

![englishNews](https://github.com/user-attachments/assets/811229e1-d651-4f84-a10b-5ed23fba5b30)

### Result:

Error: Some weights of VisionEncoderDecoderModel were not initialized from the model checkpoint at microsoft/trocr-base-handwritten and are newly initialized: ['encoder.pooler.dense.bias', 'encoder.pooler.dense.weight']
You should probably TRAIN this model on a down-stream task to be able to use it for predictions and inference.
NOPOOL OCR Result: 0 0


**Remark:** It is a raw model which requires fine-tuning for better results. As it requires training, it is not a recommended model.

---

## DTrOCR

- No proper documentation for using DTrOCR was found.
- Detailed information about specific implementation is not publicly available.

---

## EasyOCR

### Input: English Image
![englishNews](https://github.com/user-attachments/assets/811229e1-d651-4f84-a10b-5ed23fba5b30)

### Result:

Three die in two separate
incidents in Hazaribagh
inthis connection is undcrway;
Press Trust of India
Hazaribagh SP Arvind Kumar
Tettersechindustantimes com
Singh said.
another incident; the body
HAZARIBAGH:
Three persons
of a 28-year-old man was found
died in two separate incidents in
floating in Lotwa dam under
Jharkhand s Hazaribagh district;
Ichak police station limits on
police
on Wednesday.
Wednesday morning:
The lirst incident took place at
The man, identiliedas Vishal;
Jawahar Valley
under  Barhi
had gone to takea bath inLotwa
police station limits when =
car
dam
reservoir
under   Ichak
fell into Tilaiya damon Tuesday
police
station   limits
and
night, killing the driver and
drowned, police said:
another person.
The SP said the body was
The car was pulled out ofthe
handedover t0 his tamily mem-
reservoir
around
AM
bers after post-mortem exami-
Wednesday. and both bodies
nation at Sheikh Bhikhari Medi-
were recovered. An investigation
cal
and Hospital:
Sid
College =


**Remark:** The EasyOCR output was unstructured, with missing words and the inclusion of incorrect or altered characters, leading to mixed sentences and inaccurate results.

---

### Input: Marathi Image
![marathi](https://github.com/user-attachments/assets/9c18739e-8bc3-4c99-9bd8-5d176b213601)

### Result:

इस्लामाबादः भारताने ऑपरेशन
अंतर्गत पाकिस्तान आणि पाकव्याप्त काश्मीरमधील
दहशतवादी तळ उद्ध्वस्त केले. यात जैश ए-मोहम्मदच्या मुख्यालयाचाही समावेश होता. भारतीय
सैन्याच्या एअर स्ट्राईकमध्ये जैशचे मुख्यालय
नष्ट
या हल्ल्यात १०० पेक्षा जास्त
दहशतवादी मारले गेले. पाकिस्तानचे पंतप्रधान शहबाज शरीफ यांनी हल्ल्यात मारल्या गेलेल्या
नागरिकांच्या
कोटी रुपये (१०
क़२) नुकसान भरपाई देण्याची घोषणा केली
आहे. जैश ए॰्मोहम्मदचा म्होरक्या मसूद अजहरचे १४ नातेवाईक मारले गेले. त्यामुळे मसूद अजहरला
१४ कोटी रुपयांची भरपाई मिळण्याची शक्यता आहे.
भारताने ६ ७ मे च्या दरम्यान पाकिस्तानच्या पंजाब प्रांतातील बहावलपूरमध्ये जैश ए॰मोहम्मदच्या
मुख्यालयासह अनेक दहशतवादी तळांवर हल्ला केला. यात जामिया मस्जिद सुभान अल्लाह पूर्णपणे
उदध्वस्त
झाली. भारतीय अधिका्यांच्या माहितीनुसार, हल्ले फक्त दहशतवादी तळांपुरतेच मर्यादित
होते. शहबाज सरकारने नुकसान भरपाई वेगवेगळ्या श्रेणींमध्ये विभागली आहे॰ पंतप्रधान
कार्यालयाच्या प्रेस
 रिलीजनुसार, पंतप्रधान शहबाज शरीफ यांनी ही मदत ' मारका ए॰हक'
अभियानाचा भाग असल्याचे म्हटले आहे. त्यांनी मारल्या गेलेल्या लोकांच्या
 कुटुंबीयांना आणि सुरक्षा
दलांसाठी नुकसान भरपाईची घोषणा केली आहे.
'सिंदूर '
पूर्णपणे झाले. कुटुंबीयांना मिलियन


**Remark:** Many texts were missing, but most of the recognized text was accurate.

---

## Conclusion

In the course of testing OCR models, the **Tesseract** engine stood out for its **simplicity** and **effectiveness**. It was easy to integrate and use, requiring minimal configuration.

In terms of accuracy, Tesseract delivered **impressive results** — all expected words were recognized without omissions or unnecessary additions. The only minor issue observed was that a few words were concatenated together without spaces, but this did not significantly hinder the overall readability of the extracted text.

> **Conclusion:** Tesseract proves to be a **reliable option for basic OCR tasks**, especially when ease of use and acceptable accuracy are key considerations.


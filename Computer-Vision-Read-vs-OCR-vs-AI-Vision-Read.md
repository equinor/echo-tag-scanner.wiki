## Description
This manual test run is looking at the performance of Computer Vision Read (we call it just **Read**) versus Computer Vision OCR (we call it just **OCR**). The chief difference between these endpoints is that Read will also do object clarification and image description, in addition to OCR. 

**Update 06-03-2024**

New tests are added for Azure AI Vision in addition to the Computer Vision services. AI Vision appears to be a marketing rebrand to appeal to the AI popularity. The APIs still point to Computer Vision 4.x, but it seems the machine learning models have since further matured and this time around the Read API (we'll call it AI Read) gives a 100% score compared to the 77% measured about 1 year ago.

Read API definition:

https://centraluseuap.dev.cognitive.microsoft.com/docs/services/computer-vision-v3-2/operations/56f91f2e778daf14a499f20d

OCR API definition:

https://centraluseuap.dev.cognitive.microsoft.com/docs/services/computer-vision-v3-2/operations/56f91f2e778daf14a499f20d

This test uses 11 different captures from various installations and we see how accurately the OCR services respon. We ignore non-tag numbers on the signs.

The accuracy of the responses are marked as follows:
- ✔️ The tag number was perfectly read.
- 🟨 The tag number was read with up to 3 letter mistakes. It is likely that the tag number is recognized in OCR postprocessing.
- ❌ The tag number was not read or had over 3 letter mistakes. It is very unlikely that the tag number is recogized in OCR postprocessing.

## Result
Here is the tally:

**OCR**

✔️ 4 
🟨 9 
❌ 5 

- This gives us a hit rate of 22% before OCR postprocessing.
- After OCR postprocessing, the best case hit rate is 72%. Real world data is showing ~45-55%.

**Read**

✔️ 14   🟨 3  ❌ 2

- This gives us a hit rate of 77% before OCR postprocessing.
- After OCR postprocessing, the best case hit rate is 100%.

**AI Read**

✔️ 19   🟨 0  ❌ 0


## The test material
# 
![1](https://user-images.githubusercontent.com/10920843/215071383-c35ff97d-af2e-41c1-81bc-9a77d7d9679e.png)

**Expected result:** 52-LD-5173

**OCR:** No detection ❌

**Read:** 52-LD-5173 ✔️

**AI Read:** 52-LD-5173 ✔️

***

![2](https://user-images.githubusercontent.com/10920843/215071655-7a0094e3-fa9e-4528-8f09-d7737fab442f.png)

**Expected result:** 29CI262A

**OCR:** No detection ❌

**Read:** 29C1262A ✔️

**AI Read:** 29C1262A ✔️ 

***
![3](https://user-images.githubusercontent.com/10920843/215072125-9b6e06b8-3316-474f-aa0a-a7ece759f6f1.png)

**Expected result:** R-93AD214

**OCR:** 8-93AD214. 🟨

**Read:** R-93AD214. 🟨

**AI Read**: R-93AD214 ✔️

![4](https://user-images.githubusercontent.com/10920843/215072298-d06a323a-2cd9-46d6-997f-37afccbd6082.png)

**Expected result:** W-00XU203

**OCR:** W-OOXU203 🟨

**Read:** W-00XU203 ✔️

**Read AI:** W-00XU203 ✔️

***

![5](https://user-images.githubusercontent.com/10920843/215072515-d400e004-38c5-42bb-a517-b0898d46d3f3.png)

**Expected result:** JB-PBI-X

**OCR:** No detection ❌

**Read:** JB-PBI-X ✔️

**AI Read:** JB-PBI-X ✔️

***

![6](https://user-images.githubusercontent.com/10920843/215072698-b6da06a5-e64a-4c83-947a-834b48bf476b.png)

**Expected result:**

R-70JF002C

(R-85EL402A-507)

(R-85EL402B-507)

**OCR:**

R-70JF002C  ✔️

IR-8SEL402A-507) 🟨

(R.ssEL'0iE.s07i ❌


**Read:**

R-70JF002C ✔️

(R-85EL402A-507) ✔️

(R-85EL4028-507) 🟨

**AI Read:** 

R-70JF002C ✔️

(R-85EL402A-507) ✔️

(R-85EL402B-507) ✔️

***

![7](https://user-images.githubusercontent.com/10920843/215073230-6758300f-bde0-4e76-848e-ffb304309ee0.png)

**Expected result:**

R-87JC004

(R-85EL402A-530)

(R-85EL402B-530)

**OCR: **

R-87JC004 ✔️ 

(R-85EL'02A-530) 🟨

(R-85EL402B-530) ✔️


**Read:**

R-87JC004 ✔️

(R-85EL402A-530) ✔️

(R-85EL402B-530) ✔️

**AI Read:**

R-87JC004 ✔️

(R-85EL402A-530) ✔️

(R-85EL402B-530) ✔️
***

![8](https://user-images.githubusercontent.com/10920843/215073537-d231c6ec-6494-4ec9-89eb-c54312c7c0f4.png)

**Expected result:** 57-JA-401

2"-VF-54-4980-AC10A-0

**OCR:**

5UA401 🟨

2\"-VF-54-4980-ACIOA-O ❌

**Read:**

57-JA-401 ✔️

2\"-VF-54-4980-AC10A-0 ✔️

**AI Read:**

57-JA-401 ✔️

2"-VF-54-4980-AC10A-0 ✔️
***

![9](https://user-images.githubusercontent.com/10920843/215073956-cdd10724-2231-4d8b-a1eb-d5add8d65445.png)

**Expected result:**

57-JA-401

2"-AI-60-4304

**OCR:**

ST-JA-401 🟨

2\"-Al-60-4304 🟨 

**Read:**

57-JA-401 ✔️

2\"-Al-60-4304 🟨

**AI Read:**

57-JA-401 ✔️

2"-AI-60-4304 ✔️
***

![10](https://user-images.githubusercontent.com/10920843/215074224-4ab05e12-077a-4d3c-b738-b3d64b9b1b20.png)

**Expected result:** 54-LD-2371

**OCR:** 54-10-2371 🟨

**Read:**

54-LD ❌

-2371 ❌

(The word reassembler will ensure this tag number is recognized ✔️)

**AI Read:**

54-LD-2371 ✔️

***

![11](https://user-images.githubusercontent.com/10920843/215074440-17f03720-22c6-45ea-b6ff-da22ff44c5b1.png)

**Expected result:** R-811

H-08-0130

**OCR:** R-811 ✔️

H-08-0130" 🟨

**Read:**

R-811 ✔️

H-08-0130 ✔️

**AI Read:**

R-811 ✔️

H-08-0130✔️


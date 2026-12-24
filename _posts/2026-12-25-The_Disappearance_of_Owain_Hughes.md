---
title: OSINT.UK - The Disappearance of Owain Hughes
date: 2026-12-25 00:00:00 +0900
categories: [CTF/Wargame]
tags: [OSINT, OSINT.UK, Wargame]
---

# **The First Lead**

## 문제 설명

```
The Hughes family is deeply concerned. Their 19-year-old son, Owain, has abruptly left their home in Llandudno. While he had been mentioning a girlfriend in South Wales, his sudden silence and isolation have left his parents worried about his well-being.

As a Private Investigator, your first task is to review the initial evidence. We need to confirm the core facts from the family's briefing and the recovered photos before we begin tracking his journey south.

Your Task: Review the attached PDF and images to confirm the missing individual's full name, year of birth, and the city where he usually lives.

Answer Format:
- Use the osintuk{answer} format.
- Replace any spaces with underscores.
- The answer should be: Firstname_Surname_BirthYear_City

e.g. osintuk{John_Doe_2003_London}
```

번역:

휴즈 가족은 깊은 우려에 빠져 있습니다. 19세 아들 오웨인이 랜디드노에 있는 집을 갑작스럽게 떠났기 때문입니다. 그는 남웨일스에 여자친구가 있다고 언급한 적이 있었지만, 갑작스러운 침묵과 고립으로 인해 부모님은 그의 안부를 걱정하고 있습니다.

사립 탐정으로서 당신의 첫 번째 임무는 초기 증거를 검토하는 것입니다. 오웨인이 남쪽으로 이동한 경로를 추적하기 전에, 가족의 설명과 확보된 사진을 통해 핵심 사실을 확인해야 합니다.

임무: 첨부된 PDF와 이미지를 검토하여 실종자의 성명, 생년, 그리고 주로 거주하는 도시를 확인하십시오.

답변 형식:

- osintuk{답변} 형식을 사용하십시오.
- 공백은 모두 밑줄(_)로 대체하십시오.
- 답변 형식은 다음과 같아야 합니다: 이름_성_생년_도시

예: osintuk{John_Doe_2003_London}

## 주어진 파일

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_1.png)

사진 4개와 `CASE FILE - OWAIN HUGHES.pdf` 파일 하나를 준다.

## 분석

### PDF 분석

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_2.png)

PDF 파일을 보면, 실종자의 이름은 Owain Hughes, 19세, 2006년 5월 19일생이다.

Last known location과 `Owain Hughes, 19, left home in Llandudno abruptly.` 부분을 통해 거주 도시는 Llandudno인 것을 알 수 있다.

즉 답은 `osintuk{Owain_Hughes_2006_Llandudno}`

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_3.png)

---

# **A Bittersweet Memory**

```
The Hughes family has provided a collection of photos recovered from Owain's room, several of which depict a life they don't recognise.

They were particularly confused by an image of Owain posing with a dog, noting that he has never been allowed to own pets. However, the most pressing lead comes from a different photograph, a printed picture with a specific date and a handwritten note scrawled across the front.

The message simply reads: "Our favourite spot... why did Kelly have to go?"

The family has no idea who or what "Kelly" refers to. To understand Owain's movements and state of mind before he headed south, you need to find out exactly what happened at the location in this specific photo on that date.

Your Task: Identify the name of the entity Owain is referring to in his note.

Answer Format:
- Use the osintuk{answer} format.
- Replace any spaces with underscores.
- Remove all punctuation.

e.g. osintuk{Entity_Name}
```

번역

휴즈 가족은 오웨인의 방에서 발견된 사진 모음을 제공했는데, 그중 몇 장은 가족들이 전혀 알지 못하는 삶을 담고 있다.

가족들은 특히 오웨인이 개와 함께 포즈를 취한 사진에 당혹스러워했는데, 오웨인은 애완동물을 키우는 것이 허용된 적이 없었기 때문이다. 하지만 가장 중요한 단서는 다른 사진에서 나왔는데, 이 사진은 특정 날짜가 적혀 있고 앞면에 손글씨로 메모가 적혀 있는 인화 사진이다.

메시지에는 단순히 “우리가 가장 좋아하는 장소… 켈리는 왜 떠나야만 했을까?”라고 적혀 있습니다.

가족들은 “켈리”가 누구를, 혹은 무엇을 가리키는 것인지 전혀 알지 못합니다. 오웨인이 남쪽으로 향하기 전의 동선과 심리를 파악하려면, 해당 날짜에 이 사진에 찍힌 장소에서 정확히 무슨 일이 일어났는지 알아내야 합니다.

임무: 오웨인이 메모에서 언급한 대상의 이름을 파악하십시오.

답변 형식:

- osintuk{답변} 형식을 사용하십시오.
- 공백은 모두 밑줄(_)로 대체하십시오.
- 모든 구두점을 제거하십시오.

예: osintuk{실체_이름}

## 분석

![Owain (PARTIAL CORRUPTION).png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_4.png)

![Polaroid.jpg](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_5.jpg)

우선 앞에 주어진 파일과 문제 설명을 생각하면 사진 위치는 **South Wales**로 추측된다.

그리고 “해당 날짜에 이 사진에 찍힌 장소에서 정확히 무슨 일이 일어났는지” 알아내야 한다고 했으니 구글에 “South Wales 2024 12 07”을 검색했다.

이를 통해 2024년 12월 7일의 지역신문 기사를 확인할 수 있었는데, 적색 경보 수준의 태풍이 있었다고 한다.

[https://www.pressreader.com/uk/south-wales-echo/20241207/textview](https://www.pressreader.com/uk/south-wales-echo/20241207/textview)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_6.png)

그러면 “켈리”가 해당 태풍으로 인해 유실된 무언가거나 희생자일 가능성이 있다.

그가 사는 지역인 Llandudno와 kelly를 키워드로 검색해보면 한 아이스크림 가게가 나오는데, 24년에 태풍으로 문을 닫았다고 한다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_7.png)

정답: `osintuk{Kellys_Ice_Cream}`

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_8.png)

---

# **The Drone Footage**

```
Since the family suspect that Owain has headed south, it has jogged their memory. They remembered a video he sent via WhatsApp during a previous visit to his girlfriend. Owain is a bit of a drone enthusiast; when his parents asked where he was, he simply sent back some aerial footage of the coast without actually naming the location.

The family have provided the video file in case it is relevant to his current whereabouts. They hope you can pinpoint the settlement where this was filmed to give us a starting point in the south.

Your Task: Identify the name of the village or settlement nearest to where this drone footage was taken.

Answer Format:
- Use the osintuk{answer} format.

e.g. osintuk{Newton-on-the-Moor}
```

번역

가족들은 오웨인이 남쪽으로 향했을 것이라고 의심하면서, 문득 한 가지 기억이 떠올랐습니다. 오웨인이 예전에 여자친구를 만나러 갔을 때 WhatsApp을 통해 보내온 영상이 생각난 것입니다. 오웨인은 드론을 꽤 좋아하는 편인데, 부모님이 어디에 있냐고 물었을 때 그는 구체적인 위치를 밝히지 않은 채 해안가의 공중 촬영 영상만 보내왔습니다.

가족들은 이 영상 파일이 오웨인의 현재 행방과 관련이 있을지도 모른다는 생각에 자료를 제공했습니다. 그들은 여러분이 이 영상이 촬영된 마을이나 거주지를 정확히 파악해 주시면, 남부 지역에서의 수색을 위한 출발점을 마련할 수 있기를 희망합니다.

과제: 이 드론 영상이 촬영된 장소에서 가장 가까운 마을이나 거주지의 이름을 파악해 주세요.

답변 형식:

- osintuk{답변} 형식을 사용하세요.

예: osintuk{Newton-on-the-Moor}

## 분석

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_9.png)

영상은 이렇게 되어 있다.

글 쓴 시점에서 아스트라6.3이 지오게서를 매우 잘한다고는 하지만, 그냥 내가 지오게서 자체를 좋아하는 편이라 직접 해봤다.

일단 남부 지점 해안가라고 했으니 South Wales나 그곳에서 남쪽에 있는 해안가일 것이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_10.png)

구글맵 상으로는 해당 지역이 South Wales인데, 해안가는 안 보이니 여기서 남쪽에 있는 해안가일 것이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_11.png)

즉, 이 부근이라는 것. 그리고 영상을 보면 강의 하구로 추정되는데, 왜냐하면 강줄기가 바다로 이어지는 부분이 보이기 때문이다.

이 점을 중심으로 찾아보다 발견한 유력 후보가 “오그모어 바이 시 비치”이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_12.png)

영상과 비교하면 같은 색 동그라미가 같은 부분이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_13.png)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_14.png)

마을 이름이니 **Ogmore-by-Sea**가 답이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_15.png)

`osintuk{Ogmore-by-Sea}`

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_16.png)

---

# **Static on the Line**

```
A worried friend of Owain’s from North Wales has come forward. He received a brief WhatsApp audio message from Owain just before the trail went cold. Recognising the potential importance of the message, the friend forwarded it to the family, who have now passed it on to you.

The message itself is in Welsh. Owain sounds calm, telling his friend: "Dw i’n iawn, paid â phoeni. Bydda i’n cysylltu’n fuan" (I’m okay, don’t worry. I’ll be in touch soon).

While the spoken words don't appear to reveal much, it sounds like Owain sent this message as he was about to disembark from a train. We need to analyse the audio for any additional clues to determine exactly which station he might be at.

Your Task: Identify the specific train station Owain had arrived at when he sent this audio message.

Answer Format:
- Use the osintuk{answer} format.
- Replace any spaces with underscores.
- Answer in Welsh.

e.g. osintuk{Llundain_Paddington}
```

노스웨일스에 사는 오웨인의 걱정스러운 친구 한 명이 연락을 해왔습니다. 그는 오웨인의 행방이 묘연해지기 직전에 그로부터 짧은 왓츠앱 음성 메시지를 받았습니다. 이 메시지가 중요할 수 있음을 직감한 친구는 이를 가족에게 전달했고, 가족들은 이제 여러분께 이 메시지를 전해드리고 있습니다.

메시지 자체는 웨일스어로 되어 있습니다. 오웨인은 차분한 목소리로 친구에게 이렇게 말합니다. “Dw i’n iawn, paid â phoeni. Bydda i’n cysylltu’n fuan" (난 괜찮아, 걱정하지 마. 곧 연락할게)라고 말합니다.

말한 내용만으로는 별다른 단서가 보이지 않지만, 오웨인이 기차에서 내리려는 순간 이 메시지를 보낸 것으로 보입니다. 그가 정확히 어느 역에 있었는지 파악하기 위해 오디오를 분석하여 추가 단서를 찾아야 합니다.

과제: 오웨인이 이 음성 메시지를 보냈을 때 도착한 구체적인 기차역을 파악하세요.

답변 형식:

- osintuk{답변} 형식을 사용하세요.
- 공백은 밑줄(_)로 대체하세요.
- 웨일스어로 답변하세요.

예: osintuk{Llundain_Paddington}

## 분석

주어진 오디오 파일을 들으면, TTS로 나오는 “Dw i’n iawn, paid â phoeni. Bydda i’n cysylltu’n fuan" 뒤에 작은 소리로 다른 말소리가 들린다. 기차에서 내리는 순간이니 아마 이 소리가 역을 알아낼 수 있는 힌트일 것이다.

그런데, 흔히 있는 음성 분리 툴들은 노래에서 보컬만 빼는 목적인 경우가 많아서 사용해 보아도 분리가 딱히 안 되었다.

그래서 일단 들리는 걸 최대한 표현해보면 “프로쇼기, 엔 디 카나로프” 뭐 이런 식으로 들리는데, 위키피디아에서 역 리스트를 보면 앞의 “프로쇼기”로 들리는 역 이름은 없고, 카나로프 부분은 “can” 검색 시 포함된 곳이 2곳뿐이다. “Caerdydd Canolog”와 “Wrecsam Canolog”이다. 이 두 개를 답에 입력해 봤을 때 Caerdydd Canolog가 정답이었다.

답: `osintuk{Caerdydd_Canolog}`

+) 앞의 프로쇼기는 풀고 AI에게 질문해보니 **"Croeso i..."** (크로이소 이 / 크로쇼 이 — *"~에 오신 것을 환영합니다"*) 부분이라고 한다.

# **[SIDE-QUEST] - The Vanished Mansion**

```
While investigating the area near the drone footage, you might stumble upon the history of a grand estate that once dominated the cliffs. This was Dunraven Castle, a massive mansion that fell into ruin after the family who owned it faced staggering debts and "death duties" (inheritance taxes). Rather than selling it, the structure was largely stripped and eventually dynamited in the mid-20th century. Today, only the walled gardens and the building's stone "footprint" remain.

To earn these bonus points, you must look back at the mansion's peak. In 1888, architectural plans were published by the architects Williams, West and Slade detailing grand additions to the house.

Your Task: Locate the 1888 ground floor plan for the Dunraven Castle additions. In the North-West wing, right next to a bedroom and dressing room, there is a specific private room with a curved bay window. What is the name of this room as written on the plan?

Answer Format:
- Use the osintuk{answer} format.
- Replace any spaces with underscores.

e.g. osintuk{drawing_room}
```

드론 영상에 찍힌 주변 지역을 탐사하다 보면, 한때 절벽을 지배했던 웅장한 저택의 역사를 우연히 마주하게 될지도 모릅니다. 이곳은 던레이븐 성(Dunraven Castle)으로, 소유주 가문이 막대한 빚과 ‘사망세’(상속세)에 시달리다 폐허가 된 거대한 저택이었습니다. 이 저택은 매각되지 않고 내부 시설이 대부분 철거된 뒤, 20세기 중반에 결국 폭파되었습니다. 오늘날에는 담장으로 둘러싸인 정원과 건물의 석조 ‘기초 흔적’만이 남아 있습니다.

이 보너스 점수를 얻으려면 저택이 전성기를 누리던 시절을 되돌아보아야 합니다. 1888년, 건축가 윌리엄스, 웨스트, 슬레이드(Williams, West and Slade)는 이 저택에 대한 웅장한 증축 계획을 상세히 담은 설계도를 발표했습니다.

과제: 던레이븐 성 증축 공사에 대한 1888년 1층 평면도를 찾아보세요. 북서쪽 날개, 침실과 드레스룸 바로 옆에는 곡선형 퇴창이 있는 특별한 사적인 방이 있습니다. 도면에 기재된 이 방의 이름은 무엇입니까?

답변 형식:

- osintuk{답변} 형식을 사용하십시오.
- 공백은 밑줄(_)로 대체하십시오.

예: osintuk{drawing_room}

## 해결

성의 1층 평면도를 찾아보라고 하니 `1888 : Dunraven Castle floor plan` 검색을 해보았고

어찌 이미지는 찾았는데 글자가 안 보인다…

![32333190011._FMavif_.avif](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_17.avif)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_18.png)

일단 가장 왼쪽 방이긴 한데 글자가 뭉개져 있다.

일단 웹 검색하면 나오는 아무 업스케일링 사이트로 돌려보면

![스크린샷 2026-12-23 224019.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_19.png)

이렇게 나온다. owA 혹은 own인데 다 소문자이니 own room이 맞을 것이다.

flag: `osintuk{own_room}`

# **Digital Footprint**

```
With Owain now tracked to Cardiff, we need to see what he’s been doing in the city. While he was quiet on his "official" social media with family, he likely maintained a more private presence to stay connected with his new social circle.

People often include personal identifiers when creating usernames to make them easier to remember. When searching for a specific individual, it's worth considering various combinations of their name and significant words or numbers. You will likely need to experiment with several formats to find the right profile.

**Your Task:** Locate Owain’s X account and provide both his username and his unique numeric User ID.

**Answer Format:**

- Use the osintuk{answer} format.
- Use an underscore between the username and ID.
- Do not include the @ symbol.
- Format: osintuk{Username_NumericID}

e.g. osintuk{johnsmith _17895789324672}
```

오웨인이 현재 카디프에 있는 것으로 확인되었으니, 그가 그 도시에서 어떤 활동을 해왔는지 살펴볼 필요가 있습니다. 가족과 함께하는 ‘공식’ 소셜 미디어 계정에서는 별다른 활동을 보이지 않았지만, 새로운 지인들과 소통하기 위해 좀 더 사적인 계정을 운영했을 가능성이 높습니다.

사람들은 사용자 이름을 만들 때 기억하기 쉽도록 개인 식별 정보를 포함하는 경우가 많습니다. 특정 개인을 검색할 때는 이름과 의미 있는 단어나 숫자의 다양한 조합을 고려해 볼 가치가 있습니다. 올바른 프로필을 찾으려면 여러 가지 형식을 시도해 봐야 할 것입니다.

과제: 오웨인의 X 계정을 찾아 그의 사용자 이름과 고유한 숫자 사용자 ID를 모두 제공하십시오.

답변 형식:

- osintuk{답변} 형식을 사용하십시오.
- 사용자 이름과 ID 사이에는 밑줄(_)을 사용하십시오.
- @ 기호는 포함하지 마십시오.
- 형식: osintuk{사용자이름_숫자ID}

예: osintuk{johnsmith _17895789324672}

## 풀이

일단 이름이 Owain Hughes니까 이걸로 검색해보면

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_20.png)

계정이 너무 많다.

그러면 키워드를 포함하는 경우가 있다고 명시를 했으니, 우선 생년월일, 나이를 대입해보자.

2006년 5월 19일생 19세니 다 검색해보자.

우선 2006은 계정 2개가 나오는데 다 작성글이 없으니 패스.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_21.png)

0519, 060519 또한 마찬가지다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_22.png)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_23.png)

19는 좀 나오는데 다 의미 없거나 상관없는 계정이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_24.png)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_25.png)

06의 경우 대놓고 owain_hughes06 계정이 있는데 마침 생성일이 올해 1월이고 지도까지 올려 의심스럽다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_26.png)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_27.png)

ID의 경우 ID 찾는 사이트로 얻을 수 있다.

flag: `osintuk{owain_hughes06_2015498369553055744}`

# The Name Behind the Screen

```
While reviewing Owain’s public X posts, you notice something important, a personal detail that strongly suggests who he has been spending time with since arriving in Cardiff.

**Your Task:** Identify the name of Owain’s girlfriend.

**Answer Format:**

- Use the osintuk{answer} format
- Use the name exactly as shown
- No spaces or extra characters

e.g. osintuk{Anne}
```

오웨인의 X 공개 게시물을 살펴보던 중, 카디프에 도착한 이후 그가 누구와 시간을 보내고 있는지 강하게 시사하는 중요한 사실, 즉 개인적인 세부 사항을 발견하게 됩니다.

과제: 오웨인의 여자친구 이름을 알아내세요.

답변 형식:

- osintuk{답변} 형식을 사용하세요
- 표시된 대로 이름을 정확히 입력하세요
- 공백이나 불필요한 문자는 포함하지 마세요
예: osintuk{Anne}

## 분석

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_28.png)

게시글의 내용은 `Rhedeg gyda Emina i glirio ein pennau. Ddim yn siŵr a wnaeth y gwrthwyneb, serch hynny. Gobeithio y bydd pethau’n clirio’n fuan. :(` 으로 번역하면

머릿속을 비우려고 에미나와 함께 달리기를 했다. 하지만 오히려 역효과가 난 건 아닌지 모르겠다. 상황이 빨리 정리되기를 바란다. :(

라는 뜻이다. 이를 보면 여자친구의 이름은 Emina로 보이며 답은

`osintuk{Emina}`

# **[SIDE-QUEST] - What’s Occurrin’?**

```
While reviewing Owain’s X profile, something in his biography stands out. It doesn’t look like a standard personal description... Instead, it reads more like a specific reference or a quote lifted from popular culture.

Your Task: Identify the origin of the reference used in Owain’s profile biography.

Answer Format:
- Use the osintuk{answer} format
- Replace any spaces with underscores
e.g. osintuk{Not_Going_Out}
```

오웨인의 X 프로필을 살펴보던 중, 그의 약력에서 눈에 띄는 부분이 있습니다. 일반적인 자기소개와는 달리… 오히려 대중문화에서 발췌한 구체적인 인용문이나 참고 문구처럼 보입니다.

과제: 오웨인의 프로필 약력에 사용된 인용문의 출처를 파악하세요.

답변 형식:

- osintuk{answer} 형식을 사용하세요.
- 공백은 모두 밑줄(_)로 대체하세요.
예: osintuk{Not_Going_Out}

프로필 설명문은 위에서 확인한 것처럼 “and before you ask, no I don't!”이다.

이를 구글에 검색하면

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_29.png)

BBC Wales의 Owain Hughes의 joke에 관련된 영상이 있다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_30.png)

영상을 보면 웨일스어 관련 조크인 것 같은데, **Gavin & Stacey**라는 시트콤에서 나온 대사라고 한다.

그러면 답은 `osintuk{Gavin_and_Stacey}`이다.

# **The Coded Twist**

```
Following the latest developments in Cardiff, we have received a direct message from one of Owain’s close friends back home in North Wales. Owain had remained in occasional contact with this friend after leaving, but the messages became increasingly vague, as though he was worried someone else might see them.

To avoid the message falling into the wrong hands, the friend chose not to forward it to Owain’s parents directly. Instead, he contacted us privately, believing this information could explain why Owain ran, and why he is so determined to stay hidden.

The following transcript is taken from the message the friend sent to the investigator.

Message Transcript:

Hi, my name is Iestyn.
Owain’s parents told me you’re helping them to find him.
You must keep this to yourself, but Owain sent me a message.
He coded it because no one else can find out about this.
Find the right book and you’ll understand everything.

4.6.1 / 12.14.2 / 16.53.3 / 19.14.1 / 21.3.3 / 32.2.1 / 7.7.3 / 14.9.1 / 19.20.6 / 26.4.1 / 34.6.4 / 50.1.1 / 40.29.3 / 29.1.2 / 39.24.6 / 44.19.4 / 28.19.1 / 41.1.2 / 50.35.4 / 55.35.1

(The transcript and code will be given as a TXT file – IestynsMessage.txt)

Your Task: Decode the message sent by Iestyn.

Answer Format:
- Use the osintuk{answer} format
- Replace any spaces with underscores
e.g. osintuk{decoded_message_here}
```

카디프에서 일어난 최근 사태와 관련해, 우리는 노스웨일스에 있는 오웨인의 친한 친구 중 한 명으로부터 직접 메시지를 받았습니다. 오웨인은 그곳을 떠난 후에도 이 친구와 가끔 연락을 주고받았지만, 마치 다른 사람이 메시지를 볼까 봐 걱정하는 듯 메시지의 내용이 점점 모호해졌습니다.

이 메시지가 잘못된 사람의 손에 들어가지 않도록 하기 위해, 그 친구는 오웨인의 부모님께 직접 전달하지 않기로 했습니다. 대신, 이 정보가 오웨인이 왜 도망쳤는지, 그리고 왜 그렇게까지 숨어 지내려고 하는지 설명해 줄 수 있을 것이라고 믿으며 우리에게 비공개로 연락해 왔습니다.

다음은 그 친구가 수사관에게 보낸 메시지의 전문입니다.

메시지 전문:

안녕하세요, 제 이름은 이에스틴입니다.
오웨인의 부모님께서 당신이 아들을 찾는 데 도움을 주고 계신다고 말씀하셨습니다.
이 사실은 절대 비밀로 해 주셔야 합니다만, 오웨인이 저에게 메시지를 보냈습니다.
다른 누구도 이 사실을 알아서는 안 되기 때문에 암호로 보냈습니다.
올바른 책을 찾으시면 모든 것을 이해하실 수 있을 겁니다.

4.6.1 / 12.14.2 / 16.53.3 / 19.14.1 / 21.3.3 / 32.2.1 / 7.7.3 / 14.9.1 / 19.20.6 / 26.4.1 / 34.6.4 / 50.1.1 / 40.29.3 / 29.1.2 / 39.24.6 / 44.19.4 / 28.19.1 / 41.1.2 / 50.35.4 / 55.35.1

(대본과 코드는 TXT 파일(IestynsMessage.txt)로 제공됩니다.)

과제: Iestyn이 보낸 메시지를 해독하세요.

답변 형식:

- osintuk{답변} 형식을 사용하세요.
- 공백은 모두 밑줄(_)로 대체하세요.
예: osintuk{해독된_메시지}

## 분석

암호 해독에서 중요한 부분을 나는 “Find the right book and you’ll understand everything.” 부분이라 생각했다.

올바른 책을 찾으라고 하는데, 책과 숫자.숫자.숫자 형태로 된 걸 생각해보면 청구번호가 생각났다.

다만 보통 청구번호는 숫자와 알파벳(혹은 자음)으로 이루어지기 때문에 확신은 못 하겠으나, 웨일스 지역이니 웨일스 도서관의 도서 검색을 사용해봤지만, 결과가 너무 많이 나오고 특정이 불가능해 이 가설은 기각했다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_31.png)

그래서 암호와 book이 관련된 것이 뭐가 있을지 찾아보니, book cipher라는 것이 있었다.

[https://en.wikipedia.org/wiki/Book_cipher](https://en.wikipedia.org/wiki/Book_cipher)

이 방식대로면 `4.6.1`은 4쪽 6번째 줄의 첫 번째 단어라는 뜻이다.

문제는 이제 어느 책을 기준으로 하냐는 것인데, 우선 IestynsMessage.txt로 해보면 결과는 다음과 같다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_32.png)

뭔가 말이 나오긴 하는데 이게 답은 아니었고, 그냥 우연으로 보인다.

![Bedroom.jpg](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_33.jpg)

이후 주어진 사진 중 하나를 보니, 오른쪽 거울에 책 한 권이 비쳐 보인다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_34.png)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_35.png)

사진은 이런데, 거울상이니 좌우반전해 검색하면 이 책이 `<Y Gôli o Nunlle>`라는 아동용 책이라고 한다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_36.png)

책 제목 검색 시 PDF 파일이 있는데….

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_37.png)

404가 뜬다.

혹시 링크 변경인가 싶어, hwb.gov.wales를 보니 다행히 원본 PDF를 구할 수 있었다.

[https://hwb.gov.wales/resources/35378303-4fd1-4b80-bb6e-4857864deba4](https://hwb.gov.wales/resources/35378303-4fd1-4b80-bb6e-4857864deba4)

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_38.png)

이제 이 책으로 book cipher를 시도해보는데, 16.53.3에서 16쪽에는 53번 줄이 없다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_39.png)

이러면 두 번째 숫자는 줄 수가 아니고, 이러면 단어로 추측이 가능해진다.

4쪽의 6번째 단어의 1번째 글자, 12쪽 14번째 단어의 2번째 글자… 이런 식이다.

이제 이 방식대로 글자를 하나하나 따오면

```
F a l i l y a b u s e M e n o t i a f e
```

가 되고, 웨일스어 같긴 하지만 영어라 생각하고 띄어쓰기하면 **Falily abuse me not iafe**가 된다.

그런데 답이 `osintuk{Falily_abuse_me_not_iafe}`는 아니었다.

일단 이걸 웨일스어에서 번역하면

- Falily → Family
- abuse → abuse
- me → me
- not → not
- iafe → safe

이라 영어 버전인 `osintuk{Family_abuse_me_not_safe}`로 시도해보았고 이게 답이었다.

후기로 아무리 OSINT가 이런 점이 강하다 하더라도, 적어도 영어로 쓰라곤 해줬으면 좋았을 것 같다…

# **A Familiar Stop**

```
Investigator's Update: The decoded message from Task #7 changes everything. We were hired to reunite a family, but the evidence now suggests that "home" may be the most dangerous place for Owain.

Ethically, we cannot provide his location to the clients (the parents) knowing this information. However, if we simply cease the investigation, they will likely hire another investigator, or worse, they may come looking themselves.

We must change our strategy. We need to find Owain before anyone else does, not to hand him over, but to warn him, ensure he has support, and verify his safety so we can close the case on our terms. We are pressing on, but our loyalty has shifted.

Owain has now resurfaced publicly through a shared running activity posted to his X account. The route appears to cover areas around Cardiff Central and through Bute Park, suggesting he is moving confidently around the city and is familiar with the area.

However, towards the end of the run, Owain appears to have stopped briefly at a specific shop before the activity ended.

Your Task: Identify the name of the location where Owain stopped near the end of his run.

Answer Format:
- Use the osintuk{answer} format
- Replace any spaces with underscores
e.g. osintuk{location_name}
```

수사관 최신 보고: 7번 과제의 해독된 메시지가 모든 상황을 뒤바꾸었습니다. 우리는 한 가족을 재결합시키기 위해 고용되었지만, 현재 증거에 따르면 ‘집’이 오웨인에게 가장 위험한 장소일 수도 있음을 시사합니다.

윤리적으로 볼 때, 이 사실을 알게 된 이상 의뢰인(부모)에게 그의 위치를 알려줄 수는 없습니다. 하지만 단순히 수사를 중단한다면, 의뢰인들은 다른 수사관을 고용하거나, 더 나쁜 경우 직접 찾아나설 수도 있습니다.

우리는 전략을 바꿔야 합니다. 다른 누구보다 먼저 오웨인을 찾아야 합니다. 그를 넘겨주기 위해서가 아니라, 경고하고, 그가 도움을 받을 수 있도록 보장하며, 그의 안전을 확인하여 우리가 원하는 방식으로 사건을 종결하기 위해서입니다. 우리는 수사를 계속하고 있지만, 우리의 충성심은 이미 다른 곳으로 옮겨갔습니다.

오웨인은 자신의 X 계정에 공유된 달리기 활동 게시물을 통해 다시 공개적으로 모습을 드러냈습니다. 경로는 카디프 센트럴 주변과 뷰트 공원을 지나는 것으로 보이며, 이는 그가 도시를 자신 있게 돌아다니고 있으며 해당 지역에 익숙하다는 것을 시사합니다.

그러나 달리기 막바지에 오웨인은 활동이 종료되기 전 특정 상점에 잠시 멈춰 선 것으로 보입니다.

임무: 오웨인이 달리기 막바지에 멈춰 섰던 장소의 이름을 파악하십시오.

답변 형식:

- osintuk{답변} 형식을 사용하세요
- 공백은 밑줄(_)로 대체하세요
예: osintuk{장소명}

## 분석

X 게시물을 보면

![스크린샷 2026-12-24 204617.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_40.png)

달리기 기록 앱인 Strava 공유 링크가 있다.

Strava에 들어가 보면, 동선을 볼 수 있다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_41.png)

막바지에 멈춘 상점을 찾아보라 하였는데 막바지에 멈춘 상점은 Tesco Express다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_42.png)

`osintuk{Tesco_Express}`

# **Putting Together the Pieces**

```
After Owain’s stop at Tesco, his running activity ends abruptly at the nearby bus station. The sudden change in route suggests something may have happened immediately after his visit.

To investigate further, we went to the area and spoke with local witnesses. One person reported seeing a young couple having a disagreement outside the Tesco. The witness described the young man as visibly frustrated. Moments later, he stormed off towards the bus station and tore up the paper he was holding.

With help from the witness, we had a look around the area where he threw the paper and were miraculously able to recover the torn-up pieces. It appears to be a receipt.

Your Task: Reconstruct the attached torn receipt and extract the following information:
- The last 4 digits of the card used to pay
- The Clubcard points balance

Answer Format:
- Use the osintuk{answer} format
- Enter the credit digits then Clubcard balance, separated by an underscore.
e.g. osintuk{8317_21}
```

오웨인이 테스코에 들른 후, 그의 달리기 기록은 인근 버스 정류장에서 갑작스럽게 끊어집니다. 경로의 갑작스러운 변화는 그가 테스코를 방문한 직후 무언가 일이 발생했을 가능성을 시사합니다.

더 자세히 알아보기 위해 우리는 현장을 찾아가 지역 목격자들과 이야기를 나눴습니다. 한 목격자는 테스코 밖에서 젊은 커플이 다투는 모습을 봤다고 전했습니다. 이 목격자는 그 젊은 남성이 눈에 띄게 화가 난 상태였다고 묘사했습니다. 잠시 후, 그는 버스 정류장 쪽으로 화를 내며 달려가 들고 있던 종이를 찢어버렸습니다.

목격자의 도움을 받아 그가 종이를 던진 주변을 수색한 결과, 기적적으로 찢어진 종이 조각들을 회수할 수 있었습니다. 그것은 영수증으로 보입니다.

과제: 첨부된 찢어진 영수증을 복원하고 다음 정보를 추출하세요.

- 결제에 사용된 카드 번호의 마지막 4자리
- 클럽카드 포인트 잔액

답변 형식:

- osintuk{answer} 형식을 사용하세요.
- 카드 번호의 마지막 4자리와 클럽카드 잔액을 밑줄(_)로 구분하여 입력하세요.
예: osintuk{8317_21}

## 분석

![Receipt.jpg](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_43.jpg)

찢어진 영수증이다.

이거 최근 아스트라 바이럴글로 많이 돌던데, 역시나 그냥 해보겠다.

### 조각 맞추기

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_44.png)

요즘은 기본 그림판도 배경 삭제를 해주니, 이걸로 해보겠다.

일단 최대한 맞춰보면 이렇게 나온다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_45.png)

클럽카드 포인트는 3포인트 적립돼서 총 56포인트가 있고, 카드 번호 뒷자리는 AID 부분의 뒷자리 0218이라고 되어 있으니 이거라고 추측할 수 있다.

따라서 `osintuk{0218_56}`

# **The Gatekeepers**

```
Following the heated argument outside the station, the witness felt uneasy leaving the young woman alone. She decided to follow at a distance as the woman walked away from the Tesco and towards the entrance of a modern apartment building around the corner.

Seeing her fumble for her keys outside the entrance, the witness approached briefly to check she was okay. The woman brushed it off, muttering that she was fine and just wanted to get inside. As she held her keys up to the electronic fob reader, the witness caught a glimpse of a small plastic tag hanging from the keyring with the number 701.

We now have an apartment number, but we need a point of contact for the building itself. It is the block located opposite Black Sheep Coffee on Wood Street. To proceed, we need the details of the registered Managing Agent responsible for this property.

Your Task: Identify the Name and License Expiry Date of the agent connected to this building.

Answer Format:
- Use the osintuk{answer} format. - Replace any spaces with underscores (e.g., Example_Agent_Ltd).
- Separator: Use a hyphen - to separate the name and the date.
- Date: Use the format DDMMYYYY (no slashes).
e.g. osintuk{Agent_Name_Ltd-DDMMYYYY}
```

역 밖에서 격렬한 말다툼이 벌어진 후, 목격자는 그 젊은 여성을 혼자 두는 것이 마음에 걸렸다. 그녀는 그 여성이 테스코에서 나와 모퉁이를 돌면 있는 현대식 아파트 건물 입구 쪽으로 걸어가는 동안, 멀리서 뒤를 따라가기로 했다.

입구 밖에서 그녀가 열쇠를 찾느라 허둥대는 모습을 본 목격자는 잠시 다가가 괜찮은지 확인했다. 그 여성은 별일 아니라고 중얼거리며 그냥 안으로 들어가고 싶을 뿐이라며 대수롭지 않게 넘겼다. 그녀가 전자식 열쇠 인식기에 열쇠를 대는 순간, 목격자는 열쇠고리에 매달린 ‘701’이라는 번호가 적힌 작은 플라스틱 태그를 얼핏 보았다.

이제 아파트 번호는 확인되었지만, 건물 자체에 대한 연락처가 필요합니다. 이 건물은 우드 스트리트(Wood Street)에 있는 블랙 쉽 커피(Black Sheep Coffee) 맞은편에 위치한 아파트 단지입니다. 수사를 진행하려면 이 부동산을 관리하는 등록된 관리 대행사의 세부 정보가 필요합니다.

임무: 이 건물과 관련된 관리 대행사의 이름과 면허 만료일을 파악하십시오.

답변 형식:

- osintuk{answer} 형식을 사용하십시오. - 공백은 모두 밑줄(_)로 대체하십시오(예: Example_Agent_Ltd).
- 구분 기호: 이름과 날짜를 구분할 때는 하이픈(-)을 사용하십시오.
- 날짜: DDMMYYYY 형식(슬래시 없음)을 사용하십시오.
예: osintuk{Agent_Name_Ltd-DDMMYYYY}

## 분석

일단 위에서 찾았던 Tesco Express는 Cardiff Central 역 근처의 해당 장소이며 Black Sheep Coffee는 그 근처다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_46.png)

즉 아파트 단지란 커피 앞의 C형 건물이다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_47.png)

홈페이지에 들어가 관리 대행사를 찾아보면 agent license 항목이 있고 여기서 agent 이름과 만료일 확인이 가능하다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_48.png)

답: `osintuk{Urbanbubble_Ltd-12042028}`

# **Hidden in Plain Sight**

```
We now have a confirmed lead on the apartment building opposite Black Sheep Coffee, as well as the registered managing agent responsible for the property. With this information, we attempted to make contact and progress the investigation further.

Unfortunately, the managing agent refused to provide any details regarding tenants or occupants within the building, citing privacy and security reasons.

We then attempted to buzz the apartment directly. There was no answer.

At this stage, we cannot confirm whether Emina is currently inside the property, or whether she has left the area since the incident. With Owain’s whereabouts still unknown, making direct contact with her is now critical.

We need another way in. Is there any way we can identify her phone number?

Your Task: Look back through the evidence so far to see if there is anything we've missed that reveals a phone number.

Answer Format:
- Use the osintuk{answer} format.
- Enter the number without a + so it begins "07..."
e.g. osintuk{07123456789}
```

현재 블랙 쉽 커피 맞은편에 위치한 아파트 건물과 해당 부동산을 관리하는 등록된 관리 대행사에 대한 확실한 단서를 확보했습니다. 이 정보를 바탕으로 연락을 시도하고 수사를 더욱 진전시키려 했습니다.

안타깝게도 관리 대행사는 개인정보 보호 및 보안상의 이유를 들어 건물 내 세입자나 거주자에 관한 세부 정보를 제공하기를 거부했습니다.

그 후 아파트에 직접 인터폰을 눌러보았으나 응답이 없었습니다.

현재로서는 에미나가 현재 해당 건물 내에 있는지, 아니면 사건 이후 그 지역을 떠났는지 확인할 수 없습니다. 오웨인의 행방이 여전히 불분명한 상황에서, 그녀와 직접 연락을 취하는 것이 이제 매우 중요합니다.

다른 접근 방법이 필요합니다. 그녀의 전화번호를 확인할 수 있는 방법이 있을까요?

여러분의 과제: 지금까지 확보한 증거를 다시 살펴보고, 전화번호를 알 수 있는 정보를 우리가 놓친 부분이 있는지 확인해 주세요.

답변 형식:

- osintuk{답변} 형식을 사용하세요.
- 번호 앞에 +를 붙이지 말고 “07...”로 시작하도록 입력하세요.
예: osintuk{07123456789}

## 분석

그동안 확보한 증거를 다시 살펴보라 해서, 우선 떠오른 게 가족의 공식 X 계정이었다.

하지만 이건 못 찾았고, 다음으로는 처음에 주어진 이미지를 보았다.

특히 문제 이름이 **Hidden in Plain Sight**였기 때문에 뭔가 사진에 있지 않을까 싶었다.

![Bedroom.jpg](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_49.jpg)

이 사진에서는 확대해 보아도, 딱히 전화번호는 안 보인다.

![HughesFamily.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_50.png)

이 가족사진 또한, 뭐가 없다. 혹시나 해서 plain sight라 해서 눈알마다 다 확대해보기도 했는데 별거 없었다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_51.png)

이 사진에서 뭐가 나왔는데, 일단 이 사진 용량이 54.5MB로 다른 파일보다 훨씬 크고 해상도가 높다.

이걸 확대해서 둘러보다 보면, dogtag에 전화번호가 쓰여 있다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_52.png)

답: `osintuk{07700900726}`

# **The Quiet Place**

```
After progressing the investigation to the apartment building opposite Black Sheep Coffee, we attempted to make contact with Owain’s girlfriend. With no response at the door and no way to confirm whether she was inside, we reviewed the evidence again and located Emina’s phone number.

We managed to reach her directly and arranged to meet her back at her apartment later that day to discuss what had happened.

When we spoke, she appeared shaken and insisted she did not know where Owain went after the argument outside Tesco. According to her, Owain left the area immediately, heading into the bus station and disappearing from view. His whereabouts are currently unknown.

However, she did provide one crucial detail.

Emina explained that this is not the first time Owain has needed to be alone. On a previous occasion when he felt overwhelmed, he mentioned that there is a particular place he goes to unwind, somewhere quiet, away from people, where he can clear his head.

She said Owain had referenced this spot before as somewhere he goes when he needs space to think. In the past, Owain sent her an image of the location, but he never told her exactly where it was.

Emina has now forwarded that same photo to us, but she is unable to confirm where it was taken.

Your Task: Identify the location shown in the image so we can locate Owain and confirm his wellbeing.

Answer Format:
- Use the osintuk{answer} format.
- Enter the name of the person in the statue.
- Replace any spaces with underscores.
e.g. osintuk{John_Smith}

AFTER SOLVING THIS QUESTION, PLEASE VISIT THE SOLUTION TAB TO CONCLUDE THE INVESTIGATION.
```

블랙 쉽 커피 맞은편 아파트 건물로 수사를 확대한 후, 오웨인의 여자친구에게 연락을 시도했습니다. 문을 두드려도 아무런 응답이 없었고, 그녀가 안에 있는지 확인할 방법도 없었기에, 증거를 다시 검토하여 에미나의 전화번호를 찾아냈습니다.

결국 에미나와 직접 연락이 닿았고, 그날 오후 그녀의 아파트에서 만나 사건에 대해 이야기하기로 했습니다.

그녀와 통화했을 때, 그녀는 충격을 받은 듯 보였고, 테스코 앞에서 말다툼 후 오웨인이 어디로 갔는지 전혀 모른다고 주장했습니다. 그녀에 따르면, 오웨인은 곧바로 버스 정류장 쪽으로 향했고, 그 후로 행방이 묘연해졌다고 합니다. 그의 행방은 현재까지 알려지지 않았습니다.

하지만 그녀는 중요한 단서를 하나 제공했습니다.

에미나는 오웨인이 혼자 있고 싶어 했던 것이 이번이 처음이 아니라고 설명했습니다. 예전에도 오웨인이 스트레스를 받을 때면, 조용하고 사람들로부터 떨어진 곳에서 마음을 정리하기 위해 가는 특별한 장소가 있다고 말한 적이 있다고 했습니다.

그녀는 오웨인이 생각할 시간이 필요할 때 찾는 곳이라며 이 장소를 전에 언급한 적이 있다고 말했습니다. 과거에 오웨인은 그녀에게 그곳의 사진을 보내줬지만, 정확한 위치는 알려주지 않았습니다.

에미나는 이제 그 사진을 우리에게 보내줬지만, 어디에서 찍은 사진인지는 확인할 수 없다고 합니다.

과제: 오웨인의 위치를 파악하고 그의 안부를 확인할 수 있도록 사진 속 장소를 알아내세요.

답변 형식:

- osintuk{answer} 형식을 사용하세요.
- 동상 속 인물의 이름을 입력하세요.
- 공백은 밑줄로 대체하세요.

예: osintuk{John_Smith}

이 문제를 해결한 후, '해결' 탭을 방문하여 조사를 마무리하세요.

## 분석

![Location.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_53.png)

마지막은 지오게서다.

일단 이 동상으로 이미지 검색을 해보니, 비슷해 보이는 동상 사진을 찾았다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_54.png)

위치는 **Former Barry Dock Office, Barry, Wales. Exterior Open daily. Free entry.**로 해당 위치를 구글 지도로 보면 동상의 이름이 **Statue of David Davies**라는 사실까지 도출할 수 있다.

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_55.png)

답: `osintuk{David_Davies}`

# 후기

![image.png](/assets/img/2026-12-24-The_Disappearance_of_Owain_Hughes_56.png)

OSINT는 원래 개인적으로 CTF에서 나름 재미있게 하던 주제라서, 질리지 않고 풀었다.

기존에는 OSINT가 그나마 LLM으로 덜 풀리는 경향이 있어서 그런지 해외 CTF, 특히 해외 대학교 CTF에서 OSINT가 자주 나오고 특히나 지오게서가 좀 과하다 싶을 정도로 자주 나오는데, 그 경험 생각하면 이 문제는 그것보다는 양심적이었다.

뭐 지금이야 LLM 발전으로 간단한 수준의 OSINT는 딸깍컷이 가능하긴 하지만, 이 OSINT라는 주제가 은근 파고들면 재미있는 것들이 많다.

최근에 본 방법으로는 음성에서 경비행기 소리의 도플러를 뽑아내고 해당 시간에 해당 국가의 비행기 행적을 조합해 위치를 특정하는 방법도 있었다.

좀 음침하지만 일본에서 있었던 사생팬이 SNS 사진에서 눈동자에 비치는 상 가지고 주소를 찾아냈던 사건도 OSINT라 할 수 있겠다…

아무튼 이제 종강인지라 PS 쪽도 공부해야 하고 나이프도 해야 하고 할 일이 많다.

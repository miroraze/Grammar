import React, { useState, useEffect } from 'react';
import { BookOpen, CheckCircle, ChevronRight, ArrowLeft, Award, FileText, CheckSquare, Info } from 'lucide-react';

const grammarData = [
  {
    id: 1,
    title: "Present tense contrast",
    subtitle: "İndiki zamanların müqayisəsi (Simple vs Continuous)",
    theory: `İndiki Sadə (Present Simple) və İndiki Davamedici (Present Continuous) zamanlar arasındakı qrammatik fərqlər:

1. Present Simple (İndiki Sadə Zaman):
Düstur: Mübtəda + Fel (He/She/It üçün felin sonuna -s/-es artırılır).
• Daimi vəziyyətlər, ümumi həqiqətlər və təbiət qanunları üçün: "Water boils at 100°C."
• Təkrarlanan hərəkətlər və vərdişlər üçün (often, usually, always, sometimes, every day ilə): "She always wakes up early."
• Cədvəl üzrə baş verən gələcək hərəkətlər üçün (qatar, təyyarə, film saatları): "The train leaves at 8 PM."

2. Present Continuous (İndiki Davamedici Zaman):
Düstur: Mübtəda + am/is/are + Fel-ing.
• Danışıq anında (hal-hazırda) baş verən hərəkətlər üçün (now, at the moment, currently): "I am studying English now."
• Müvəqqəti vəziyyətlər və dəyişməkdə olan proseslər üçün (these days, this week): "She is living with her friend this week."
• Şikayət bildirən təkrarlanan hərəkətlər üçün ("always" ilə birgə tənqid mənasında): "He is always losing his keys!" (O həmişə açarlarını itirir - əsəbilik).

⚠️ DİQQƏT (State Verbs - Vəziyyət felləri):
Bəzi fellər davamedici zamanda (ing ilə) İŞLƏNMİR. Bunlara hisslər (like, love, hate), düşüncə (know, believe, understand), sahiblik (have, belong) felləri aiddir. Məsələn: "I am knowing you" SƏHVDİR, "I know you" DOĞRUDUR. "Have" sahiblik bildirəndə (I have a car) ing qəbul etmir, lakin fəaliyyət bildirəndə (I am having breakfast) edə bilər.`,
    questions: [
      { q: "Listen! The birds ___ beautifully outside.", options: ["sing", "are singing", "sings", "is singing"], answer: 1, explanation: "Cümlənin əvvəlindəki 'Listen!' (Qulaq as!) sözü hərəkətin məhz danışıq anında baş verdiyini göstərir. Ona görə də Present Continuous (are singing) işlənməlidir." },
      { q: "My brother ___ in a bank, but this month he ___ a course in London.", options: ["works / is taking", "is working / takes", "works / takes", "is working / is taking"], answer: 0, explanation: "Bankda işləməsi daimi vəziyyətdir (works), lakin bu ay kursa getməsi müvəqqəti bir prosesdir (is taking)." },
      { q: "I ___ what you mean, but I don't agree.", options: ["am understanding", "understands", "understand", "understanding"], answer: 2, explanation: "'Understand' (anlamaq) vəziyyət (state) felidir və hərəkət bildirmədiyi üçün (ing) qəbul edərək davamedici zamanda işlənə bilməz." },
      { q: "Water ___ at 0 degrees Celsius.", options: ["is freezing", "freezes", "freeze", "are freezing"], answer: 1, explanation: "Bu dəyişməz bir təbiət qanunu, elmi bir faktdır. Ümumi həqiqətlər həmişə Present Simple (freezes) ilə verilir." },
      { q: "Why ___ you ___ my clothes without asking? It's so annoying!", options: ["do / always take", "are / always taking", "have / taken", "did / took"], answer: 1, explanation: "Birinin mütəmadi etdiyi hərəkətdən şikayətləndikdə 'always' sözü Present Continuous (are always taking) ilə işlənir." },
      { q: "The movie ___ at 8:30 PM tonight.", options: ["start", "is starting", "starts", "starting"], answer: 2, explanation: "Kino, qatar, avtobus və s. kimi rəsmi cədvəl üzrə olan gələcək hadisələr üçün Present Simple (starts) istifadə olunur." },
      { q: "Can you call back later? I ___ a shower right now.", options: ["have", "has", "am having", "having"], answer: 2, explanation: "Burada 'have' sahiblik bildirmir, fəaliyyət bildirir (have a shower - duş almaq) və 'right now' (hal-hazırda) baş verdiyi üçün 'am having' olur." },
      { q: "This soup ___ delicious! What's in it?", options: ["tastes", "is tasting", "taste", "tasted"], answer: 0, explanation: "'Taste' burada yeməyin ümumi dadı mənasında vəziyyət felidir, ona görə də -ing qəbul etmir (tastes)." },
      { q: "He usually ___ coffee, but today he ___ tea.", options: ["drinks / drinks", "is drinking / drinks", "drinks / is drinking", "drink / is drinking"], answer: 2, explanation: "Ümumi vərdiş 'usually' ilə (drinks), ancaq bugünkü fərqli, müvəqqəti seçim 'today' ilə davamedici zamanda (is drinking) verilir." },
      { q: "___ you ___ to the party tonight?", options: ["Do / go", "Are / going", "Have / gone", "Did / go"], answer: 1, explanation: "Bu axşam üçün (tonight) artıq planlaşdırılmış gələcək şəxsi tədbirlər üçün də Present Continuous (Are you going) istifadə oluna bilər." }
    ]
  },
  {
    id: 2,
    title: "Past tense",
    subtitle: "Keçmiş zaman (Simple, Continuous, Perfect)",
    theory: `Keçmiş zaman qrupu keçmişdə olub bitmiş hadisələri fərqli aspektlərdən təsvir etmək üçündür.

1. Past Simple (Keçmiş Sadə Zaman):
Düstur: Qaydalı fellər + ed, Qaydasız fellər isə kökündən dəyişir (V2).
• Keçmişdə dəqiq bir vaxtda olub bitmiş hərəkətlər (yesterday, last week, in 1999, two days ago): "I visited Rome last year."
• Keçmişdə bir-birinin ardınca baş vermiş ardıcıl hərəkətlər: "He woke up, washed his face, and left the house."

2. Past Continuous (Keçmiş Davamedici Zaman):
Düstur: was/were + Fel-ing.
• Keçmişdə müəyyən bir vaxt ərzində davam etməkdə olan hərəkətlər: "At 8 PM yesterday, I was watching TV."
• Keçmişdə davam edən uzun bir hərəkətin başqa qısa bir hərəkət tərəfindən kəsilməsi ("when" və "while" bağlayıcıları ilə): 
"I was sleeping (uzun hərəkət) when the phone rang (qısa kəsici hərəkət)."
"While she was reading, he was cooking." (Eyni anda davam edən paralel hərəkətlər).

3. Past Perfect (Keçmiş Bitmiş Zaman):
Düstur: had + Felin 3-cü forması (V3).
• Keçmişdə baş vermiş iki hadisədən DAHa ƏVVƏL olanını vurğulamaq üçün istifadə olunur (Keçmişin keçmişi). 
"When I arrived at the station (2-ci hadisə), the train had already left (1-ci və daha əvvəlki hadisə)."`,
    questions: [
      { q: "While I ___ down the street, I ___ an old friend.", options: ["walked / saw", "was walking / was seeing", "was walking / saw", "walked / was seeing"], answer: 2, explanation: "Küçə ilə getmək davamlı uzun bir prosesdir (was walking), dostu görmək isə anidən baş verib bu prosesi kəsən qısa hərəkətdir (saw)." },
      { q: "By the time we got to the cinema, the film ___.", options: ["started", "was starting", "has started", "had started"], answer: 3, explanation: "Bizim kinoteatra çatmağımızdan (got) DAHA ƏVVƏL film başlamışdı. Keçmişdən əvvəlki hərəkət Past Perfect (had started) ilə verilir." },
      { q: "What ___ you ___ at 10 PM last night?", options: ["did / do", "were / doing", "had / done", "are / doing"], answer: 1, explanation: "Keçmişdə (last night) DƏQİQ bir saatda (at 10 PM) hərəkət proses halında olduğu üçün Past Continuous (were doing) işlənir." },
      { q: "I ___ a loud noise, so I ___ the window to look outside.", options: ["heard / opened", "was hearing / opened", "heard / was opening", "had heard / open"], answer: 0, explanation: "Bir-birinin ardınca baş verən keçmiş hərəkətlərdir. 'Hear' həm də state feli olduğu üçün (ing) qəbul etmir. İkisi də Past Simple-dır (heard / opened)." },
      { q: "She ___ to London in 2015.", options: ["was moving", "had moved", "moves", "moved"], answer: 3, explanation: "Keçmişdəki dəqiq bir il (in 2015) göstərildiyi üçün ancaq Past Simple (moved) işlənə bilər." },
      { q: "I ___ my keys. I couldn't get into the house.", options: ["lost", "was losing", "had lost", "have lost"], answer: 2, explanation: "Evə girə bilməməyindən (couldn't get - keçmiş) əvvəl açarları itirdiyini vurğulayır. Keçmişdəki nəticədən əvvəlki səbəb Past Perfect (had lost) tələb edir." },
      { q: "As soon as he ___ the message, he called me.", options: ["was reading", "read", "reads", "has read"], answer: 1, explanation: "'As soon as' (kimi) bir hərəkətin digərindən dərhal sonra bitdiyini göstərir. Keçmişdə ardıcıl bitmiş hərəkətlər Past Simple (read / called) ilə verilir." },
      { q: "It ___ heavily when the accident ___.", options: ["rained / happened", "was raining / was happening", "was raining / happened", "had rained / happened"], answer: 2, explanation: "Qəza baş verən anda (happened - qısa kəsici) yağışın yağması davam edən bir fon prosesi idi (was raining)." },
      { q: "When I was a child, I ___ chocolate every day.", options: ["was eating", "eat", "ate", "had eaten"], answer: 2, explanation: "Keçmişdəki vərdişlər və təkrar olunan vəziyyətlər (uşaq olanda) Past Simple (ate) ilə ifadə edilir." },
      { q: "They ___ each other for 10 years before they got married.", options: ["knew", "had known", "were knowing", "know"], answer: 1, explanation: "Evlənmədən (got married - keçmiş) DAHA ƏVVƏL başlanan və davam edən vəziyyət (had known). 'Know' vəziyyət felidir, ona görə 'had been knowing' olmaz." }
    ]
  },
  {
    id: 3,
    title: "Modals: advice, obligation, prohibition",
    subtitle: "Modal fellər: Məsləhət, Məcburiyyət, Qadağa",
    theory: `Modal fellər cümlənin əsas mənasını (məcburiyyət, tövsiyə və s.) təyin edir və özündən sonra həmişə felin başlanğıc (to-suz) forması gəlir.

1. Advice (Məsləhət): should / shouldn't, ought to
• Bir şeyin edilməsinin doğru və ya yaxşı fikir olduğunu bildirir.
"You should see a doctor." (Həkimə görünsən yaxşı olar).
"You shouldn't eat too much sugar." (Çox şəkər yeməməlisən - tövsiyə).

2. Obligation (Məcburiyyət): must / have to
• Must: Danışanın öz daxilindən gələn və ya onun tətbiq etdiyi güclü məcburiyyət. "I must study tonight." (Özümə söz vermişəm, oxumalıyam).
• Have to: Xarici amillərdən, qanunlardan və qaydalardan gələn məcburiyyət. "I have to wear a uniform at work." (İş qaydasıdır, məcburam).
• Keçmiş məcburiyyət üçün yalnız "had to" işlənir (Must-ın keçmişi yoxdur).

3. Prohibition (Qadağa) və No Obligation (Zərurət yoxdur): mustn't / don't have to
DİQQƏT: Bunlar tamam fərqli mənalar verir!
• Mustn't (və ya can't): QƏTİ QADAĞA! Bunu etməyə icazən yoxdur. "You mustn't smoke here." (Burada siqaret çəkmək qadağandır).
• Don't have to (və ya needn't): ZƏRURƏT YOXDUR. Etsən də olar, etməsən də olar, məcburi deyil. "Tomorrow is Sunday, so I don't have to wake up early." (Sabah bazardır, tez oyanmağa məcbur deyiləm/zərurət yoxdur).`,
    questions: [
      { q: "You ___ drive on the right side of the road in the UK. It's against the law.", options: ["mustn't", "don't have to", "shouldn't", "can't"], answer: 0, explanation: "Qanuna ziddir ('against the law') ifadəsi bunun qəti bir qadağa olduğunu göstərir. Qadağalar 'mustn't' ilə verilir." },
      { q: "I ___ wear glasses because my eyesight is very bad.", options: ["should", "must", "have to", "ought to"], answer: 2, explanation: "Gözləri zəif olduğu üçün eynək taxmağa obyektiv (xarici vəziyyətdən yaranan) şəkildə məcburdur. Bu halda 'have to' daha uyğundur." },
      { q: "You ___ pay for the museum. Entrance is free today.", options: ["mustn't", "don't have to", "shouldn't", "couldn't"], answer: 1, explanation: "Giriş pulsuzdur, yəni pul ödəmək qadağan deyil, sadəcə buna ehtiyac/məcburiyyət yoxdur (don't have to)." },
      { q: "You look terribly tired. You ___ go to bed immediately.", options: ["must", "have to", "should", "don't have to"], answer: 2, explanation: "Bu bir qanun və ya məcburiyyət deyil, yorğun görünən birinə verilən güclü və dostça bir məsləhətdir (should)." },
      { q: "Students ___ use their phones during the final exam.", options: ["don't have to", "shouldn't", "needn't", "mustn't"], answer: 3, explanation: "İmtahan zamanı telefondan istifadə etmək ciddi bir qayda pozuntusudur və qəti şəkildə qadağandır (mustn't)." },
      { q: "When I was at school, we ___ wear a strict uniform.", options: ["must", "had to", "should", "have to"], answer: 1, explanation: "Söhbət keçmiş zamandan (When I was) gedir. 'Must' və 'Have to'nun keçmiş zaman forması yalnız 'had to'dur." },
      { q: "You ___ read this book! It is the best novel I've ever read.", options: ["should", "have to", "must", "can"], answer: 2, explanation: "Burada 'must' qanuni məcburiyyət deyil, şəxsi olaraq güclü şəkildə edilən tövsiyəni (strongly recommend) bildirir." },
      { q: "If you want to pass the test, you ___ study harder.", options: ["ought to", "mustn't", "don't have to", "can"], answer: 0, explanation: "'Ought to' məna olaraq 'should' (məsləhət) ilə eynidir. İmtahandan keçmək üçün daha çox oxumaq məsləhətdir." },
      { q: "She ___ work on Saturdays. Her company gives her the weekend off.", options: ["mustn't", "shouldn't", "doesn't have to", "hadn't to"], answer: 2, explanation: "Şirkət həftəsonu istirahət verir, yəni şənbə günləri işləməyə məcbur deyil/zərurət yoxdur (doesn't have to)." },
      { q: "You ___ touch that wire! It's dangerous.", options: ["don't have to", "mustn't", "needn't", "should"], answer: 1, explanation: "Təhlükəli olduğu üçün bu telə toxunmaq həyat üçün risklidir və qəti qadağandır (mustn't)." }
    ]
  },
  {
    id: 4,
    title: "Talking about the future",
    subtitle: "Gələcək haqqında danışmaq (Will vs Going to)",
    theory: `Gələcək planları, qərarları və təxminləri fərqli məna çalarları ilə bildirmək üçün əsasən 3 forma istifadə olunur:

1. WILL (Future Simple):
• Anidən verilən qərarlar (danışıq anında ağla gələn): (Kimsə qapını döyür) "I will open it." (Mən açaram).
• Təxminlər və şəxsi fikirlər (heç bir maddi sübut olmadan, "I think, I believe, maybe" kimi sözlərlə): "I think she will win the race."
• Söz vermək, təklif, təhdid və ümid bildirərkən: "I promise I will call you."

2. BE GOING TO:
• Əvvəlcədən planlaşdırılmış qərarlar və niyyətlər: "I am going to buy a new car next week." (Artıq qərarımı vermişəm, pulu hazırlamışam).
• Gözümüzün önündə olan sübuta əsaslanan təxminlər (qara bulud, yıxılmaq üzrə olan adam): "Look out! You are going to drop those plates!" (Diqqətli ol! Boşqabları salacaqsan!).

3. PRESENT CONTINUOUS (İndiki Davamedici):
• "Be going to" kimi planları bildirir, lakin ondan fərqi odur ki, bu plan artıq dəqiqləşib, 100% təşkil edilib (bilet alınıb, görüş təyin edilib). "I am flying to Paris tomorrow." (Biletim cibimdədir).`,
    questions: [
      { q: "A: It's very cold in here. \nB: I ___ close the window.", options: ["am going to", "will", "am closing", "close"], answer: 1, explanation: "Otağın soyuq olduğunu öyrənən anda dərhal qərar verib pəncərəni bağlayır. Anidən verilən qərarlar 'will' ilə ifadə edilir." },
      { q: "Look at those dark clouds in the sky! It ___ rain.", options: ["is going to", "will", "is raining", "rains"], answer: 0, explanation: "Qara buludlar fiziki və açıq bir sübutdur. Sübuta əsaslanan təxminlərdə 'is going to' işlənir." },
      { q: "I have bought the tickets. We ___ to Paris next Friday.", options: ["will fly", "fly", "are flying", "are going fly"], answer: 2, explanation: "Biletlər artıq alınıb. Gələcək üçün dəqiqləşmiş və hazırlığı görülmüş şəxsi təşkilatlar (arrangements) Present Continuous (are flying) ilə verilir." },
      { q: "I'm sure you ___ pass the exam. Don't worry.", options: ["are going to", "will", "pass", "are passing"], answer: 1, explanation: "'I'm sure' (əminəm) şəxsi fikir və gələcəyə inam bildirdiyi üçün, həmçinin sübut olmadığı üçün 'will' istifadə olunur." },
      { q: "A: Why are you turning on the TV? \nB: I ___ watch the news.", options: ["will", "am going to", "am watching", "watch"], answer: 1, explanation: "Televizoru açmasının səbəbi (niyyəti) əvvəlcədən düşünülmüşdür, xəbərlərə baxmağı planlaşdırıb deyə televizoru açır (am going to)." },
      { q: "I promise I ___ tell anyone your secret.", options: ["am not going to", "won't", "don't", "am not telling"], answer: 1, explanation: "Söz vermək (promise) vəziyyətlərində həmişə 'will' (və ya inkarı 'won't') istifadə edilir." },
      { q: "Watch out! The ladder is falling! You ___ fall!", options: ["will", "are falling", "are going to", "fall"], answer: 2, explanation: "Nərdivan artıq yıxılır, yəni yıxılmaq üzrə olduğu göz qabağındadır (sübut var). Bu cür qaçılmaz hallarda 'are going to' olur." },
      { q: "Perhaps we ___ meet again someday.", options: ["are meeting", "are going to", "will", "meet"], answer: 2, explanation: "'Perhaps' (bəlkə də) sözü qeyri-müəyyənlik və təxmin bildirdiyinə görə burada yalnız 'will' uyğundur." },
      { q: "What ___ you ___ do this weekend? Any plans?", options: ["will / do", "are / going to", "do / do", "are / doing"], answer: 1, explanation: "Birinin niyyətini və ya qabaqcadan etdiyi planını (Any plans?) soruşarkən 'are going to do' strukturu işlədilir." },
      { q: "I ___ 30 years old next month.", options: ["am going to be", "am being", "will be", "am"], answer: 2, explanation: "Yaşın artması bizim qərarımız və ya planımız deyil, qaçılmaz bir gələcək həqiqətidir. Qanunauyğun gələcək hadisələr 'will' ilə verilir." }
    ]
  },
  {
    id: 5,
    title: "The passive",
    subtitle: "Məchul növ (Passive Voice)",
    theory: `Məchul növ cümlələrdə hərəkəti EDƏN şəxs deyil, hərəkətin ÜZƏRİNDƏ İCRA EDİLDİYİ əşya/şəxs (tamamlıq) cümlənin əvvəlinə gətirilir və əsas vurğu obyektin üzərində olur.

Əsas Düstur: to be (Müvafiq zamanda) + V3 (Felin 3-cü forması/Past Participle).

Zamanlara görə 'to be' felinin dəyişməsi:
• Present Simple Passive: am / is / are + V3
  (Active: Millions read this blog. -> Passive: This blog is read by millions.)
• Past Simple Passive: was / were + V3
  (Active: Fleming discovered penicillin. -> Passive: Penicillin was discovered by Fleming.)
• Future Simple Passive: will be + V3
  (Active: They will build a bridge. -> Passive: A bridge will be built.)
• Present Perfect Passive: has / have been + V3
  (Active: Someone has stolen my bike. -> Passive: My bike has been stolen.)
• Modals Passive: modal + be + V3 (must be done, should be written)

Hərəkəti edəni (icraçını) cümlənin sonunda bildirmək istədikdə "by" (tərəfindən) sözönündən istifadə olunur (məs: by Shakespeare). Materialı bildirmək üçün isə "with" işlənir (məs: filled with water).`,
    questions: [
      { q: "The telephone ___ by Alexander Graham Bell in 1876.", options: ["invented", "was invented", "has invented", "is invented"], answer: 1, explanation: "1876-cı il (keçmiş zaman) olduğu üçün Past Simple Passive olmalıdır. Telefon öz-özünü kəşf edə bilməz, kəşf EDİLMİŞDİR (was + V3)." },
      { q: "Hundreds of emails ___ every day in our office.", options: ["are sending", "sent", "are sent", "send"], answer: 2, explanation: "'Every day' indiki zamana işarədir. Emaillər göndərir yox, göndərilir. Deməli, Present Simple Passive (are sent) lazımdır." },
      { q: "The project ___ by tomorrow evening.", options: ["will finish", "will be finished", "is finished", "finishes"], answer: 1, explanation: "'Tomorrow' (sabah) gələcək zamandır. Layihə kimisə bitirmir, layihə BİTİRİLƏCƏK. Gələcək zaman məchulu 'will be + V3' (will be finished) formasıdır." },
      { q: "My car ___ at the moment. I have to take the bus.", options: ["is repairing", "repairs", "is being repaired", "was repaired"], answer: 2, explanation: "'At the moment' (hal-hazırda) Present Continuous zamanıdır. Maşın təmir olunma ərəfəsindədir, məchul növün davamedicisi (is being + V3) işlənir." },
      { q: "The thief ___ by the police yet.", options: ["hasn't caught", "didn't catch", "wasn't caught", "hasn't been caught"], answer: 3, explanation: "'Yet' hələ də, indiyə qədər deməkdir və Present Perfect tələb edir. Oğru tutulmayıb, məchul növ Perfect formada 'has not been caught' olur." },
      { q: "Harry Potter books ___ into more than 80 languages.", options: ["translated", "have been translated", "are translating", "translate"], answer: 1, explanation: "Keçmişdən indiyə qədər olan tərcümə prosesi vurğulanır. Kitablar tərcümə edilib (have been translated - Present Perfect Passive)." },
      { q: "Smoking ___ inside the building.", options: ["is not allowed", "does not allow", "has not allowed", "will not allow"], answer: 0, explanation: "İçəridə siqaret çəkməyə icazə VERİLMİR (ümumi qadağa)

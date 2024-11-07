# Navigating the PAGASA weather information system 
**Ricarido M. Saturay, Jr.**

updated: November 7, 2024

## PAUNAWA
Ang mga nakasulat dito ay hindi opisyal na impormasyon mula sa PAGASA. Ibinabahagi ko lang ang aking paraan para mas maunawaan at magamit ko ang impormasyong galing sa PAGASA website.   

## Weather info hacks
_(This is from my [Facebook post, as of November 5, 1500H PST](https://www.facebook.com/ricsaturay/posts/pfbid0pZSsrt8MAKu1qCL1xJAtTmvSoiiPC5zDzrcmyTBNahE5Hra3nnms1D7weoN3ex5Jl?))_

Sharing my weather info hack kapag may bagyo, para sa mga interested (at nahihilo sa streaming info sa socmed):

1. Kung gusto mo malaman ang lakas ng hanging dala ng bagyo na may lead time (e.g., ilang oras bago mo maramdaman yung lakas ng hangin?):  [https://bagong.pagasa.dost.gov.ph/.../severe-weather...](https://bagong.pagasa.dost.gov.ph/tropical-cyclone/severe-weather-bulletin)

2. Kung gusto mo malaman ang dami ng ulang dala ng bagyo sa lugar mo sa loob ng isa hanggang tatlong araw: 
[https://bagong.pagasa.dost.gov.ph/weather/weather-advisory](https://bagong.pagasa.dost.gov.ph/weather/weather-advisory)

Ito ring #2 ang ginamit kong batayan para ipakita na halos tumutugma naman ang forecast ng Pagasa sa aktwal na ulan na tumama sa Bicol at Batangas (tingnan ito: [https://www.facebook.com/share/p/1Eogf2iJBw/](https://www.facebook.com/ricsaturay/posts/pfbid02ahSZcrWUurcapzUhgHhkMt819BxAP7an3sMT9RzRb2KbVDHXFvq58ZDVW4FTczRGl?)). 

Sa ngayon, ok pa ako sa Pagasa website bilang pangunahing pinagkukunan ng impormasyon. Tempting tumingin sa iba-ibang sources, at mayroon ka rin namang makukuhang dagdag na info sa mga yun. Pero kadalasan nagiging info overload rin para sa akin. 

Kaya ako, dito muna sa DOST-PAGASA (https://bagong.pagasa.dost.gov.ph/) info. Yes, marami pang pwedeng iimprove rito. Kaya pagtulung-tulungan natin. 

Kayo, ano ang weather info hack niyo kapag may bagyo?

[#MarcePH](https://www.facebook.com/hashtag/marceph?__eep__=6&__cft__[0]=AZWjD8d3n7uSC4-ZezI8LqcPhtoomYfjg2tb62za0jH7owqDYdZhkCP7XIzyP6sLs0nHAI3HEnrVUeLvuPk9T0jHUWI1KPTqNrK1HOAc0eMF1HmQL6TjNeSZ89WkbHmLWkg&__tn__=*NK-R)
 
## Ano'ng impormasyon ang kailangan mo?
Ito ay pagpapalawig (expansion) ng isinulat kong ["Weather info hacks" sa Facebook](https://www.facebook.com/ricsaturay/posts/pfbid0pZSsrt8MAKu1qCL1xJAtTmvSoiiPC5zDzrcmyTBNahE5Hra3nnms1D7weoN3ex5Jl?)). Ipinapakita ng flowchart sa ibaba ang organisasyon ng impormasyon mula sa homepage ng [PAGASA](https://bagong.pagasa.dost.gov.ph/). Pwede ka magsimula sa kung ano ang impormasyon na kailangan mo. Kadalasan, ito ay ang mga nasa pulang kahon na nasa kanan (hal., BAHA, LANDSLIDE). Mula sa mga ito, sundan pabalik ang pinagmulan ng impormasyon hanggang makarating ka sa mga ulat o bahagi ng website na nagtataglay ng hinahanap mong impormasyon. 

Halimbawa, kung interesado ako sa ULAN sa Baguio City, kailangan kong tingnan ang **Heavy rainfall outlook**, na makikita ko sa **Weather advisory**, na matatagpuan naman sa **Homepage > Weather > General Weather**. Kailangan ko rin tingnan ang **Heavy rainfall warning** at **Thunderstorm warning**, na makikita ko sa **Homepage > Regional forecasts > Northern Luzon**. 

Hindi ko sinama sa flowchart sa ibaba ang lahat ng impormasyon sa website ng PAGASA. Isinama ko lang ang sa tingin ko ay mga kritikal na impormasyong hinahanap ng ating kababayan kapag masama ang lagay ng panahon. 

Para malaman kung delikado ba ang lugar niyo sa baha, landslide, o stormsurge,  maaaring sumangguni sa mga hazard map ng LGU, sa [HazardHunterPh](https://hazardhunter.georisk.gov.ph/), o sa [Project NOAH](https://noah.up.edu.ph/).   


```mermaid
graph LR

%%A[Square Rect] -- Link text --> B((Circle))
%%A --> C(Round Rect)
%%B --> D{Rhombus}
%%C --> D

HANGIN(HANGIN)
DAGAT(DAGAT)
ULAN(ULAN)
ULAN(ULAN) --> LANDSLIDE(LANDSLIDE)
ULAN(ULAN) --> BAHA(BAHA)
STORMSURGE(STORM SURGE) --> BAHA(BAHA)

%%Hazardmaps((hazard maps))
%%style Hazardmaps stroke-width:4px
%%Hazardmaps((hazard maps)) --> LANDSLIDE(LANDSLIDE)
%%Hazardmaps((hazard maps)) --> BAHA(BAHA)
%%Hazardmaps((hazard maps)) --> STORMSURGE(STORM SURGE)

%%classDef HAZARDS fill:#f96,stroke-width:4px
style ULAN stroke:#f00,stroke-width:4px
style HANGIN stroke:#f00,stroke-width:4px
style STORMSURGE stroke:#f00,stroke-width:4px
style BAHA stroke:#f00,stroke-width:4px
style LANDSLIDE stroke:#f00,stroke-width:4px
style DAGAT stroke:#f00,stroke-width:4px

0(PAGASA Homepage) --> 3(Regional forecasts for NLuz, NCR, SLuz, Vis, Min)
%% 3(Regional forecasts for NLuz, NCR, SLuz, Vis, Min) --> 3.1(Regional weather forecast - daily)
%% 3(Regional forecasts for NLuz, NCR, SLuz, Vis, Min) --> 3.2(Extended weather outlook - 5-day)  
3(Regional forecasts for NLuz, NCR, SLuz, Vis, Min) --> 3.3(Rainfall warning - 3-hour)
3(Regional forecasts for NLuz, NCR, SLuz, Vis, Min) --> 3.4(Thunderstorm warning)


0(PAGASA Homepage) --> 1(Weather)
1(Weather) --> 1.1(General Weather)
%% 1.1(General Weather) --> 1.1.1(Daily weather forecast)
%% 1.1(General Weather) --> 1.1.2(Weekly weather outlook)
1.1(General Weather) --> 1.1.3(Weather advisory)
1.1.3(Weather advisory) --> 1.1.3.1(Heavy rainfall outlook - 1 to 3 days)


0(PAGASA Homepage) --> 2(Tropical Cyclone)
%% 2(Tropical Cyclone) --> 2.1(TC advisory)
2(Tropical Cyclone) --> 2.2(TC bulletin)
2.2(TC bulletin) --> 1.1.3(Weather advisory)
2.2(TC bulletin) --> 2.2.1(TC Wind Signal)
2.2(TC bulletin) --> 2.2.4(Hazards on coastal waters)
%% 2(Tropical Cyclone) --> 2.3(TC threat potential forecast)
2(Tropical Cyclone) --> 2.4(Forecast storm surge)


0(PAGASA Homepage) --> 4(Flood)
4(Flood) --> 4.1(Flood information)
4.1(Flood information) --> 4.1.3(Metro Manila flood monitoring)
4.1(Flood information) --> 4.1.1(18 major river basins)
4.1(Flood information) --> 4.1.2(Dams subbasins)
4(Flood) --> 4.2(Dam information)
4.2(Dam information) --> 4.1.2(Dams subbasins)


3.4(Thunderstorm warning) --> ULAN(ULAN)
3.3(Rainfall warning - 3-hour) --> ULAN(ULAN) 
1.1.3.1(Heavy rainfall outlook - 1 to 3 days) --> ULAN(ULAN)

4.1.1(18 major river basins) --> BAHA(BAHA)
4.1.2(Dams subbasins) --> BAHA(BAHA)
4.1.3(Metro Manila flood monitoring) --> BAHA(BAHA)  

2.2.1(TC Wind Signal) --> HANGIN(HANGIN)
2.4(Forecast storm surge) --> STORMSURGE(STORM SURGE)
2.2.4(Hazards on coastal waters) --> DAGAT(DAGAT)

```

**To cite this work**:

Saturay, Ricarido Jr. (2024). _Navigating the PAGASA weather information system_. Daluyong. Retrieved \<date of access\> from [https://github.com/ricsatjr/daluyong/wiki/warning-lead-time-and-class-suspensions](https://github.com/ricsatjr/daluyong/wiki/navigating-PAGASA-weather-info)


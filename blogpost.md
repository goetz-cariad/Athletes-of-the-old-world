# Athletes of the Old World - an Udacity Data Science project

<p align="center">
    <img src="./res/wrestler.jpg" alt="Palé - ancient Greek wrestling">
    <figcaption>Palé - ancient Greek wrestling by 
        <a href="https://commons.wikimedia.org/wiki/User:Fingalo">Fingalo</a>
        <a href="https://creativecommons.org/licenses/by-sa/2.0/de/deed.en">(CC BY-SA 2.0 de)</a>
    </figcaption>
</p>

---

As part of my journey through the [Udacity Data Scientist Nanodegree](https://www.udacity.com/course/data-scientist-nanodegree--nd025), I was challenged to select and analyze one dataset out of a catlogue of different topics. Being fascinated by the ancient world -especially the Roman Empire- I was excited when I discovered the *Athletic Festivals* dataset within the [Project Mercury](https://projectmercury.eu/datasets/) collection. This dataset originates from the [Connected Contests Project](https://connectedcontests.org/), which explores athletic competitions in antiquity.

## My Goals

For this project, I set myself three guiding questions:

1. **Who was the most “famous” athlete of the ancient world?**
2. **Was theren any "home advantage" for local athletes?**
3. **Can we predict popular sports by region using basic machine‑learning techniques?**

Before diving into analysis, however, the first major challenge was cleaning and restructuring the data.

---

## Exploring the Dataset

The dataset is split across five CSV files, all downloaded automatically if not present in the working directory. While that part was easy, the real work started when I began exploring the content. I quickly noticed several data-quality issues:

- Missing or inconsistent references between tables  
- Duplicates  
- Typos  
- Multiple spellings or counts for identical entries  
- Ambiguous or incomplete relationships between athletes and contests  

Another interesting observation: although the project is often associated with the Roman Empire, **the data actually focuses on Ancient Greek athletes and competitions**, albeit from roughly the same time periods. This is an important detail for interpreting the results.

This can also be seen in on the website of the **Connected Contests** project:  
https://connectedcontests.org/database/persons/

![Heritage distribution in the Mediterranean](./res/heritage.png)

This map highlights how widely distributed the athletes in the dataset were across the Mediterranean world, spanning regions such as Lydia, Ionia, Egypt, Italy, the Peloponnese, and beyond.  
It also illustrates the strong concentration of athletic heritage in the Aegean basin — consistent with the historical prominence of Ancient Greek athletic culture.

---

## Data Cleaning

Data cleaning formed the largest part of the project. To straighten out the inconsistencies, I introduced a **new unique identifier** for each dataframe and used it to re-establish proper relationships across tables.

I also created a visualization to illustrate the relationships between persons, contests, locations, and disciplines´which can be explored in the notebook.

---

## Identifying the Most Successful Athlete

To answer my first research question, I wrote a function that compiles a full description of any athlete in the dataset. Using this, I retrieved details of the athlete with the highest number of recorded victories. Their detailed profile appears at the end of this article but here are the top three athletes:

<p align="center">
    <img src="./res/medals.png" alt="Most successful ancient athletes" width="60%">
</p>

---

## Analyzing the success rate of local athletes

My second question was if there was a significantly high number of local athletes winning the competition.  
My motivation was that in antiquity, travel across the Mediterranean was difficult, expensive, and often dangerous. Many athletes would therefore have had far fewer opportunities to compete outside their home regions. In addition to logistical factors, familiarity with local training grounds, festivals, judges, and climate could also have influenced athletic success.

I found that **14.7% of all recorded victories** were achieved by athletes competing in their own home region.

<p align="center">
    <img src="./res/home_advantage.png" alt="Ratio of winning athletes" width="30%">
</p>

This value is remarkably high. It strongly suggests that:

- Travel constraints limited participation in distant contests,  
- Local festivals attracted strong regional participation and talent, and  
- Home‑region familiarity provided a meaningful competitive edge.

While not comparable to modern sports statistics (which involve far more structured and internationalized competition), it still provides valuable insight into how geography shaped ancient athletic success

---

## Predicting Popular Sports by Region

For my third goal, I explored whether regional preference influenced athletic specialization.

I used a **Scikit‑learn decision tree classifier** combined with a `LabelEncoder` to handle the many categorical (string-based) features.

The results were surprisingly promising:

- **Sports category prediction:** ~35% accuracy (across 15 categories)  
- **Sports discipline prediction:** ~32% accuracy (across 138 disciplines!)

These values may not sound high at first glance, but considering the large number of possible classes, the model clearly found meaningful patterns. It suggests that **regions had distinct athletic traditions and preferences**.

I also experimented with adding the athletes’ time periods as features, but the model’s accuracy barely changed—indicating that **regional sports preferences remained quite stable over time**.

Looking at the actual accuracy by categories we can see that the accuracy is focused around few disciplines and categories.  
This is expected here and points towards that regions were not completely distinct but shared pereferences in their sports.

<figure class="half">
    <img src="./res/cat_accuracy.png" alt="Top categories in prediction accuracy" width="48%">
    <img src="./res/disc_accuracy.png" alt="Top disciplines in prediction accuracy" width="48%">
</figure>

---

## Featured Athlete: Marcus Aurelius Demostratos Damas

Among all individuals restored and cleaned in the dataset, one athlete stands out above the rest:  
**Marcus Aurelius Demostratos Damas** — a remarkably decorated competitor from antiquity.

### 📜 Background

Marcus Aurelius Demostratos Damas was active **sometime between 147 and 217 CE**.  
He originated from **Sardis (Lydia)**, a prominent city in western Asia Minor.

### 🏟️ Athletic Disciplines

He competed in several combat-related sports, including:

- **Pankration** (ancient mixed martial arts)  
- **Pygme** (boxing)
- **Unknown combat discipline** (record incomplete)  

### 🏅 Competitions & Achievements

Damas participated in **at least 49 recorded contests** across the ancient world.  
What makes him exceptional is that he **won all 49** of the contests for which results are known — an extraordinary achievement indicating both dominance and fame.

### 🎖️ Titles & Honors

He held numerous prestigious titles that reflect high status in ancient athletic and civic life:

- *Archiereus xystou*  
- *Xystarches*  
- *Periodonikes*  
- *Paradoxos*  
- *Piktis aleiptos*

Additionally, he was awarded **honorary citizenship** in many cities across the Mediterranean world, highlighting his broad recognition:

- Korinthos (Corinthia)  
- Antinooupolis (Egypt)  
- Delphi (Phokis)  
- Neapolis (Italy)  
- Kaisareia Tralleis (Caria)  
- Elis (Elis)  
- Miletos (Ionia)  
- Athens (Attica)  
- Alexandria (Egypt)  
- Smyrna (Ionia)  
- Nikomedeia (Bithynia)  
- Sparta (Lakonia)  
- Sardis (Lydia)  
- Pergamon (Mysia)  
- Ephesos (Ionia)  
- Argos (Argeia)

Such a wide distribution of honorary citizenships strongly suggests that Damas was not only successful but also widely celebrated.

### 🔗 More Information

The full profile of Marcus Aurelius Demostratos Damas is available in the Connected Contests database:  
https://connectedcontests.org/database/persons/213

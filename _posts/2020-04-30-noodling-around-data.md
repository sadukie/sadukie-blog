---
title: "Noodling Around with Data"
author: sadukie
date: "2020-04-30T20:10:00.000Z"
last_modified_at: "2026-12-14T03:00:00.000Z"
description: "Sadukie pokes around the Kaggle Ramen Ratings dataset with pandas and Seaborn to see what stories the data tells about brands, countries, star ratings, and ramen styles."
tags: training
image: /assets/images/2020-noodling-around-data/ramen-chart.png
image_alt: "Noodling Around with Data: a ramen bowl whose noodles rise out of it as a bar chart, with chopsticks resting on the rim, beside the line \"Data is everywhere, and it has stories to tell.\""
---

One of my favorite things about tech is the ability to work with data. It's everywhere, and it has stories to tell. Data analysts, engineers, and scientists can peek at the data, shape the data, and create visualizations that tell those stories.

Kaggle is one of the many resources I use as I work on building a practical data engineering curriculum. Recently, I discovered [the Ramen Ratings dataset](https://www.kaggle.com/residentmario/ramen-ratings). I grew up with Maruchan, and I married into a Chinese family, so I've been exposed to various other brands as well.

I wanted to poke around the data and generate some visualizations to see what stories I could find about ramen.

### Brands in the Ramen Ratings Dataset

With the 2580 records, I was curious to see which brands had the most entries in the dataset. Using pandas, I created a bar graph to show the top 10 brands with the most amount of frequency in the dataset.

![Bar chart of the 10 brands with the most entries in the Ramen Ratings dataset: Nissin leads with about 380, followed by Nongshim, Maruchan, Mama, Paldo, Myojo, Indomie, Samyang Foods, Ottogi and Lucky Me! at roughly 35 to 100 each](/assets/images/2020-noodling-around-data/brands-bar-chart.png){: width="389" height="348" loading="lazy" decoding="async"}

Looking at this graph, Nissin had the most ratings by a longshot. Do we know why this is? No. But there are quite a few **hundred** more Nissin ratings compared to the others. Also, keep in mind that I am looking at the top 10 Brands with values - there are many others. In fact, there are 355 different Brand values in this dataset.

### Countries with 5-Star Rated Ramen

I was curious to see if the country mattered when it came to 5-star rated ramen. There are many countries in the list with 5-star rated ramen. This horizontal bar graph below shows that Japan had the most 5-star ratings, with mostly Asian countries except the USA.

![Horizontal bar chart of top countries with 5-star rated ramen: Japan has the most at about 74, then Malaysia, Taiwan, South Korea, Singapore, USA, Indonesia, Hong Kong, Thailand and China](/assets/images/2020-noodling-around-data/countries-5-star-chart.png){: width="461" height="278" loading="lazy" decoding="async"}

### Star Ratings Distribution

As I wanted to see how the ratings were distributed in the dataset, I created a histogram to understand this:

![Histogram of star ratings in the Ramen Ratings dataset: few ratings below 3 stars, with most between 3.5 and 5, peaking around 3.5 to 4](/assets/images/2020-noodling-around-data/ratings-histogram.png){: width="389" height="278" loading="lazy" decoding="async"}

Looking at the histogram, there are a higher amount of ratings between 3.5-5.0.

### Does Style of Ramen Matter?

Since Style is one of the fields we can access, I was curious to see how the ratings stacked up for each style. I created a boxplot, styled with Seaborn, to see how the ratings were by Style:

![Seaborn box plot of star ratings by ramen style: Cup, Pack, Tray and Bowl mostly between 3 and 4.5, Box mostly near 5, a single Can at 3.5 and a single Bar at 5](/assets/images/2020-noodling-around-data/style-boxplot.png){: width="376" height="262" loading="lazy" decoding="async"}

Looking at this box plot, most of the styles rated between 3 and 4.5, with Box ramen having a lot of 5-star ratings. There is one Can entry in this dataset, with a 3.5-star rating - [Pringles Nissin Top Ramen Chicken Flavor Potato Crisps](https://www.theramenrater.com/2017/08/01/2513-pringles-nissin-top-ramen/). And that Bar... for ramen eaters who are thinking... "Ramen Bar?!? What...?!?" Komforte Chockolate released a Ramen Bar that has [a 5-star rating](https://www.theramenrater.com/2013/08/31/1155-komforte-chockolates-savory-ramen/) in this dataset.

### Conclusion

This gives you a high level overview of what to expect if you ever visit [The Ramen Rater](https://www.theramenrater.com/). It looks like he reviews a variety of brands - though Nissin is the most common by a longshot. There are a variety of forms that ramen comes in, and the form doesn't seem to matter - the reviews are still across the board in the average to awesome range, as opposed to less than 3.

This also gives you some insight on creating visualizations - these were created using Python, pandas, and Seaborn.

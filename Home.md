# Amazon Fine Food Reviews Analytics

## Problem
For this analysis the Amazon Fine Food Reviews dataset was taken into consideration, which contains about 600,000 reviews of gastronomic products released on Amazon from 1999 to 2012. <br><br>
### The dataset is in CSV format and each line has the following fields:
* Id,
* ProductId (unique identifier for the product),
* UserId (unique identifier for the user),
* ProfileName,
* HelpfulnessNumerator (number of users who found the review helpful),
* HelpfulnessDenominator (number of users who graded the review),
* Score (rating between 1 and 5),
* Time (timestamp of the review expressed in Unix time),
* Summary (summary of the review),
* Text (text of the review).

### In order to be able to carry out analyzes, this project involves the use of three distinct technologies:
* MapReduce
* Hive
* Spark

The analyzes with these three instruments were carried out locally and on amazon web services

## Analytics
### There are three job for each technologies:
1. Generate, for each year, the ten words that were most used in the reviews (field summary) in order of frequency, indicating, for each word, its frequency, or the number of occurrences of the word in the reviews of that year.
2. Generate, for each product, the average score obtained in each of the years between 2003 and 2012, indicating ProductId followed by all the average scores obtained in the years of the interval. The result must be ordered according to the ProductId
3. Generate pairs of products that have at least one user in common, or that have been reviewed by the same user, indicating, for each pair, the number of users in common. The result must be ordered according to the ProductId of the first element of the couple and, if possible, must not present duplicates.

## Job 1

![job1](http://simonececcarelli.altervista.org/BigData/AmazonFineFood/firstLocal.PNG)

## Job 2

![job2](http://simonececcarelli.altervista.org/BigData/AmazonFineFood/secondLocal.PNG)

## Job 3

![job3](http://simonececcarelli.altervista.org/BigData/AmazonFineFood/thirdLocal.PNG)
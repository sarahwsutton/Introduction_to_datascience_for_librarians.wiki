### 4.1 Introduction

This chapter begins a deep dive into the uses of data science techniques in libraries in the next few chapters. Rather than begin with obtaining data, the first step in the data lifecycle, we begin with a closer look at, arguably, the most important step in using data because knowing what our data must look like in order for us to conduct an analysis is incredibly helpful in all of the stages its lifecycle. Knowing what type, amount, and format of data is needed to answer a research question allows us to more efficiently obtain only the data we really need and in the format we need, whether we're using existing data or collecting new data. That step is data cleansing and it is estimated to make up to 80% of a data scientists time (Sarih et al., 2019) as is shown in Figure 4.1.

Figure 4.1 Percent of work time spent by data scientists.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-Sarih%20image.png)

### 4.2 Data Cleansing

Data cleansing is simply cleaning and organizing data so that they can be manipulated and analyzed. It "refers to the process of identifying errors, anomalies, and inconsistencies in the dataset" (Amit, 2024). Consider a spreadsheet that contains the names and addresses of the people to whom I regularly send Christmas cards. My spreadsheet includes the dates on which I sent and recieved cards from each person. It is important to me to be able to sort my spreadsheet by date so that I can tell who I haven't heard from in a while. But, sometimes I am inconsistent in the way I enter my dates. One year I might use MM-DD-YY, the next I might use MM-DD-YYYY, and back when I started my sheet, I might have used Month Day, Year. When I try to sort (organize) my spreadsheet by the date I last received a card from someone, the sort will not be correct if I've used multiple different formats for those dates! In order to get a correctly sorted list, I have to clean up those dates so they are all expressed in the same way. Voila! Data cleansing!

Cleansing data is imperitive because messy data can create skewed or even false results. It is also time consuming and many data scientists' least favorite part of the reseach process (Press, 2013). So, what is messy data? It is not just data in conflicting formats as was the case in my spreadsheet example. It can also include missing data points, duplicate data points, and even incorrect data points.

### Steps for cleansing data

There are a few, basic steps to cleansing data. What they look like in specific practice will vary depending on the type of data, but in general they are:

1. Managing duplicate data. Duplicates should generally be removed.
2. Managing missing data. What to do about missing values depends on the type of data, the size of the data set, and the number of data points that are missing.
3. Standardizing data formats. As in the Christmas card dates example, it is usually a good idea to ensure that all data points for a particular variable are expressed the same way.
4. Managing outliers. Outliers are data points that appear very different from the majority of data points for a given variable. Their management may include determining whether they are errors and whether to ignore them, both of which depend on the type of date and size of the data set.

### 4.3 Data Transformation

Data transformation is related to but slightly different from data cleansing. Sometimes raw data may not come in the form needed for the tests the researcher wishes to perform. "Data transformation refers to formatting, restructuring, and modifying the original data to a more suitable or recommended format" (Amit, 2024). For instance, certain statistical tests can only be performed effectively on certain types of data. This means that raw data may need to be transformed from one type to another.

Data transformation differs from data cleansing in that it applied to data that is already ready for (e.g. already cleansed) analysis. One example of data transformation is performing mathematical operations such as applying a logarithm to a numerial (ratio) variable in order to obtain values that can be plotted on a normal distribution because a normal distribution* is a requirement for a number of statistical operaions. But before such a transformation is performed, the data should be clean, e.g. free of duplicates, missing values and outliers dealt with, and standardized in format.
___

* A normal distribution is a probability distribution that is symmetrical around the mean creating a bell shaped curve when graphed.

### Exercise 4.1 Simple Data Cleansing

Most data cleansing can be programmed. In this exercise, we will practice cleansing data using pre-written Python code.

For this simple data cleansing exercise, we'll use the weather data for Emporia KS in October 2024. To start with, we'll load the data from the .csv file we created in the exercises in chapter 2, which I've modified slightly for this exercise. Download it from [Oct_temps.csv](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/Oct_temps.csv). Upload it to either you Colab temporary files or your Google Drive, then copy the file path and enter it below.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-1.png)
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-2.png)

Notice the first column in the dataframe, this column is called the index although that label doesn't appear at the top of the column. It contains a unique numerical label for each row of the dataframe. No matter how we might sort this dataframe, the row number "goes with" the row it is first assigned to.

Also notice that the first row is numbered "0." This is a Python convention. It's important to be aware of this when we start counting the total number of rows in our dataframe.

Let's check to see how many rows are in our dataframe.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-3.png)

Notice the the 32 rows is correct because we know that October has 31 days and we see that the first row below the column names contains some text. This happened because the .csv file we loaded into our dataframe had two rows of column labels. It means that we have one row for weather data for each of the 31 days in October plus that extra row of text.

This is the first thing we're going to clean up in our dataframe. We'll do that by giving our columns more understandable labels and getting rid of that extra row of text.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-4.png)
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-5.png)

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-6.png)
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-7.png)

Great! Now we have 31 rows!

Now we can start working through the steps described earlier in this chapter for cleansing data. First up is checking for duplicates. In this case, we're looking at weather data for each of the 31 days in October 2024. That tells us that the column that has to be checked for duplicates is column called "Oct."

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-8.png)

Great, no duplicates! Next, we'll look for missing data in our dataframe.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-9.png)
![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-10.png)

The result shows that there are 3 missing values in our dataframe and that they're all in the column "MaxTemp."

Next we need to know which rows the missing values are in.

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/4-11.png)

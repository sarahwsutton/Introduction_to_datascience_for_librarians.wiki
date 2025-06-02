### 7.1 Introduction

Data analysis refers to manipulating a set of data in some way in order to answer a research question. In the research data life-cycle, analysis happens about mid-way through the process after planning, collection, cleaning, and, perhaps, initial visualization. Remember that we noted in chapter 4 that cleaning data in preparation for analysis is often the most time consuming part the work of a data scientist. In large part, this is because data are messy. But it is also because data analysis is very carefully planned at the start of a research project. Along with identifying a research problem and question(s), at the start of a research project the researcher will have identified what kind(s) of data will be used to answer their research questions and how that data will be used. Those decisions are often driven by the researcher's philosophical approach to research that was discussed in [Chapter 3](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/wiki/Chapter-3-%E2%80%90-Data-and-Data-Management), section 3.1 on types of data. A researcher may even do a pilot test of their data analysis process to ensure that the type of data that is to be collected will yield appropriate results.

### 7.2 Numeric data analysis

The analysis of numeric data, that is quantitative data, often makes use of the branch of mathematics known as statistics. Because there are entire courses and entire degrees in statistics and because this textbook assumes no prior mathematical or statistical knowledge, coverage of numeric data analysis here will necessarily be broad and shallow. The hope being that it will inspire a desire for additional leaning in the reader. Having said that, in this section we will cover some of the basic assumptions and approaches to statistics.

One of the most basic assumptions of statistics is that something is being measured or counted. It could be test scores or temperatures or the number of cats with six toes in Key West, FL. No matter what is being measured, when the measurements differ enough from what would happen by chance, statistics tells us that there is reason to believe that there is a relationship between or among the things that are being measured.  For instance, if test scores for a group of students that received a special lesson are higher than the scores of students who did not receive the special lesson, then, everything else being equal, there may be reason to believe that there is a relationship between the special lesson and higher test scores. Often, more statistical may be used to verify and/or quantify the relationship. 

But, another of the most basic assumptions of statistics is that just because there is reason to believe that a relationship exists does not mean that the relationship is causal. That is, just because the number of cats with six toes in Key West, FL rose between 2000 and 2025 and the price of eggs rose between 2000 and 2025 does not mean that the the number of cats with six toes in Key West, FL **caused** the price of eggs to rise.

There are two very basic types of statistical analysis that are commonly done on numeric data: descriptive analysis and inferential analysis. 

Inferential statistical analysis is used to make inferences, that is to draw conclusions, based on the chance that (probability of) a particular result is almost impossible. We say "almost impossible" because what is being measured is usually a representative group of the things to be measured rather than all of the things in existence. This is because it is rarely cost effective to measure all of the things in existence. If you've read a journal article reporting on research that used inferential statistics you may have seen those results reported with an "alpha" of 0.05 or 0.01. The alpha figure tells you how close the chances are that the result being reported could have happened just by chance (rather than being caused by something). For example, if the alpha for the test scores example given above was 0.01, you could say that the likelihood  that one group of students got higher test scores than the other *just by chance* is very small, only 1%. That also means that, everything else being equal, there is a 99% likelihood that it was the special lesson and not just chance that caused the higher test scores.

The other basic type of statistics that we often run into are descriptive statistics. Descriptive analysis of numeric data is used to describe the data, that is, to describe the characteristics of the thing that is being measured. Descriptive methods are related to inferential methods in that descriptive methods may be used to determine whether a group of things being measured for a research study (called a sample) is representative of the entire are close enough the the measurements from the entire 

### 7.3 Textual data analysis

Until quite recently, textual data analysis was associated with qualitative data analysis, which meant "analysing the subjective meaning or the social production of issues, events, or practices by collecting non-standardized data and analysing texts and images (Flick, 2022). With the advent of dramatically lower costs for massive data storage combined with machine learning came the ability to use computers to analyze textual data. In this context, massive data refers not only to more data than can be store in a spreadsheet but also more data than can be stored on a single computer, petabytes, exabytes, zettabytes, and yottabytes of data. Figure 7.1 depicts a table that should give you some idea of what those amounts of data mean. This is more data than a human could possibly analyze. Being able to store such massive amounts of data lead directly to being able to analyze these data using computers.

Figure 7.1 Examples of Data Volumes

![](https://github.com/sarahwsutton/Introduction_to_datascience_for_librarians/blob/main/7-1.png)
Source: Nasa. (n.d.). Data volume units. https://mynasadata.larc.nasa.gov/print/pdf/node/273#:~:text=Peta%2D%20means%201%2C000%2C000%2C000%2C000%2C000;%20a%20Petabyte,a%20Yottabyte%20is%201%2C000%20Zettabytes 

From the fields of computer science, information science, statistics, and linguistics developed text-mining, natural language processing, and machine learning. All three are closely related in both their development and use. Text mining leverages natural language processing techniques to analyze and understand unstructured text data, and then uses machine learning algorithms to extract valuable insights, such as identifying patterns, relationships, and meaning from the text. Before we can talk about how to use them, we need to define them. 

* Natural language processing (NLP) is a specific area within ML that focuses on enabling computers to process and understand human language. NLP techniques are crucial for text mining because they allow computers to extract meaningful information from text (IBM, 2025). 

* Machine learning (ML) is a broad field of artificial intelligence (AI) that allows computers to learn from data without being explicitly programmed. It involves using algorithms to identify patterns, make predictions, and automate tasks (Google Cloud, n.d.).

* Text mining applies NLP techniques and ML algorithms to extract knowledge and insights from unstructured text data. It's essentially a data analysis approach that focuses on textual data (IBM, 2023).

We also need to define the term algorithm. An algorithm in this context means a precise set of instructions used by a computer to solve a problem or perform a calculation ("Algorithm," 2025). Algorithms are powerful and they used for some things you may be familiar with but, perhaps, had not thought about. Algorithms are used to determine the order in which database search results are presented. Consider the last time you searched *Library and Information Science Source,* what order were your search presented in? You might answer, in order of their relevance to my search terms. That's correct, but how did the EbscoHost platform decide what was more relevant and what was less relevant? The answer is we don't know specifically, both because EbscoHost, like Google, does not share the specifics of their algorithms, but also because EbscoHost allows the libraries that subscribe to their databases to make some (not all) of the decisions about relevance.


 





Influence of chat bots / AI: AI (large language models, natural language processing, machine learning ARE artificial intelligence).
* Use of text-based data and copyright (proprietary library databases; analyzing HathiTrust data without viewing it)
* https://aws.amazon.com/what-is/sentiment-analysis/#:~:text=A%20sentiment%20analysis%20system%20helps,customers%20associate%20with%20negative%20sentiment. 
* library-centric analyses
> * numeric: changes in language spoken at home over time
> * textual: sentiment w/r/t library spending & new programs
 
## References

365 Data Science. (2025). *What is a distribution in statistics?* Retrieved May 30, 2025 from https://365datascience.com/tutorials/statistics-tutorials/distribution-in-statistics/

Algorithm. (2025). In *Wikipedia.* http://en.wikipedia.org/wiki/Algorithm#:~:text=In%20mathematics%20and%20computer%20science,performing%20calculations%20and%20data%20processing.

Google Cloud. (n.d.). *What is machine learning (ML)?* Retrieved May 29, 2025 from http://cloud.google.com/learn/what-is-machine-learning

Flick, U. (2022). *An introduction to qualitative research* (7th ed.). Sage.

IBM. (2023). *Leveraging user-generated social media content with text-mining examples.* Retrieved May 29, 2025 from https://www.ibm.com/think/topics/text-mining-use-cases#:~:text=streamline%20the%20process.-,What%20is%20text%20mining?,giving%20companies%20a%20competitive%20edge.

IBM. (2024). *What is NLP (natural language processing?* Retrieved May 29, 2025 from http://ibm.com/think/topics/natural-language-processing#:~:text=Statistical%20NLP&text=This%20relies%20on%20machine%20learning,on%20Touch-Tone%20telephones).

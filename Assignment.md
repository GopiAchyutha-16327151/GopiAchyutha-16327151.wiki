# ****ICP 1 Documentation****

## # Description: The assignment is about the reading the unstructured data given in the .txt file and making the operations based on the text file.

## Objective : The object of this ICP is at the end to know how to perform and retrieve the values or the results that is required

## Design/Implementation : 
1) We have to import the given library files.
   import nltk ---natural language tool kit library
   nltk.download('punkt')
   import pandas as pd--to read csv files* 
   from nltk.tokenize import sent_tokenize --divide the text into sentences
   from nltk.tokenize import word_tokenize----divide the sentences into tokens
   from nltk.probability import FreqDist--to get frequency
   import matplotlib.pyplot as plt--to plot the data!

![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/library%20import.PNG?raw=true)

2)Next we will mount our google drive on the colab run the code below and follow the instructions the G drive will be mounted on drive -> MyDrive
  from google.colab import drive
  drive.mount('/content/drive')

![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/Mount%20of%20google%20drive.PNG)

3) Readind the files as a pandas dataframe
   dataset=pd.read_csv("/content/drive/MyDrive/data/input_file.txt",delimiter="\t")
   dataset
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/Reading%20files%20from%20pandas.PNG)

4)converting the data frame to text
  text= dataset.to_string()
  text
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/converting%20data%20frame%20to%20text.PNG)

5)Breaking the text into sentences
  tokenized_text = sent_tokenize(text)
  print(tokenized_text)
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/breaking%20the%20text%20into%20sentences.PNG)

6) Breaking the text into words
  tokenized_word=word_tokenize(text)
  print(tokenized_word)
  Print(len(tokenized_word))
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/breaking%20the%20text%20into%20words.PNG)

7)finding the frequencies distribution
  fdist = FreqDist(tokenized_word)
  print(fdist)
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/finding%20the%20frequency%20distribution.PNG)

8)Data analysis tasks.

fdist1=fdist.pop('peoples')--The task is used to pop the values
print(fdist1)

fdist2=fdist.items()--The task is used to find the items
print(fdist2)

fdist3=fdist.B()--The task Return the total number of sample values (or "bins") that
have counts greater than zero
print(fdist3)

fdist4=fdist.keys()--The task is used to find the keys
print(fdist4)
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/3%20codes%20snippets%20of%20pop%2Ckeys%2Citems.PNG)

D. Screenshots of code and Data analysis tasks
![](https://github.com/GopiAchyutha-16327151/GopiAchyutha-16327151/blob/main/Screenshots/3%20codes%20snippets%20of%20pop%2Ckeys%2Citems.PNG)

F. Conclusion :
1) In this ICP I have learned how to read the data from drive and make the sentences into words and perform operation on it.
2) Uploading screenshots and creating youtube video 



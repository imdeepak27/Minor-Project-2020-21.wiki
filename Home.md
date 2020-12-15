Welcome to the Minor-Project-2020-21 wiki!
STEPS FOR BUILDING THE MODEL BASED ON THE RESEARCH PAPER

1. Load images with captions
{
	"img" : [cap_1, cap_2, cap_3.....],
	"img" : [cap_1, cap_2, cap_3.....]
}
--------------------------------------------
2. Text Cleaning
	a. lower case
	b. remove punctuations
	c. remove numbers
--------------------------------------------
3. Build Vocabulary => return unique words
--------------------------------------------
4. Save captions in a file
--------------------------------------------
5. Load Model (Inception),Include top=false
Predict Method-pass images one by one
in Return-u get image features-store it (features dictionary)
key-image,value-features
return n save in a file.
--------------------------------------------
6. Load Flickr_8k.trainImages.txt 
split /n (:-1)data
Create function(desc.txt file,train images )
  A)Open desc file N READ
  B)Create blank dictionary-store data-key:image,value-list(image corresponding descriptions)
'<start> ' + " ".join(image_caption) + ' <end>'
descriptions[image].append(desc)
--------------------------------------------
7. fetch all descriptions
8. apply tokenization on all descriptions
9. find voacb_size
10. find the caption with max_length
11. create input-output sequence pairs from the image description
12. make a function to create the sequences
{'img':[descriptions]} + tokenized_data
{'img':[features]}
max_length_of_caption
-------------------------------------------
13. iterate all the descriptions of the image and encode the sequence
14. split one sequence into multiple X,y pair
15. iterate till len of the seq and split into input and output pair
16. apply pad sequences
17. encode output sequence
18. store them in 3 different list
19. Build one model
20. Do Prediction
------------------------------------------












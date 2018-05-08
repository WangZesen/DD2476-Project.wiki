# Presentation

## introduce the whole framework
1. Hi, my name is Zehang, this is Ruiyang, Zesen, and Zitao. We are focusing on the building a better application based on craigslist second-hand website goods, with a lot of novel functions, in order to provide users better shopping experience. We will first introduce the whole framework and then more details about the functions.

2. Here are two brief flow chart of our system. On the left-hand side, it is the procedure how we prepare the search engine. We firstly crawl 30 classes, more than 80,000 goods from the website. There are two streams here. We filter the text data (title, description, metadata) and insert them with their ids into the search engine backend (with the help of elastic search). The right-hand stream shows that we extract image feature vector for each good and store them into our image data engine (we have discussed some strategies for image representation).

3. The right-hand side chart shows how the user interacts with our system. In the search stage, the user can choose to search with only text query, only image query, or the combination of them. We also give many options for ranking and filtering the result. The system can silently collect the user's view time and use the data for recommendation system.

## text search: Zitao
Then comes to our user interface. Our backend server is written in Python and the frontend HTML with library Bootstrap and jQuery.

To optimal users' experience, we have added some basic features to our websites.
* 1. Facets retrieval for filtering: 
  
***
After entering a text query, the elastic search will return a list of the retrieved products. For the products it returned, they have multiple facets such as condition, manufacturer, and size. For each facet, different products can have multiple labels such as excellent, new or old. Our task is to show these different labels so that users can choose the exact label he wants to filter the products. Note that we will show the most-often occurred labels first, so it will be easier to find the exact facet label.
* 2. Sort with preference rule
  
***
Users can choose the sorting rule they want from the available options such as price (low first), date (new first). Then the retrieved list will be arranged as the selected sorting rule.
* 3. Price interval
   
***
Another feather is the price interval setting. Users can set the expected price limitation to the search engine so it will only show the products within the price range.

Besides of these features, we have also completed some further features:
* 1. Search Statistic
After the search result is retrieved, a chart of the price distribution will be shown, which will give the users a clearer view of the products market.
* 2. Spell Check
When the user is typing text query into the input box, it will show some of the recommended words below. This will be helpful if the user makes a typo, as he can just click the recommended suggestion below, it will automatically replace the mis-spelling words to the select one.
* 3. Recommendation System
We also implement a recommendation system in our search engine. When the user has made a search, the system will collect the user's focus products. We scan user's view time on each of the products, so when the user makes another search, the system will generate a recommendation products list which the user may be interested in.

## image search
1. Now we turn to image search. There are huge demands on image retrieval for a second-hand shopping website. Imagine this is a Swedish shopping website and all of them are in Swedish. The international student cannot understand the meaning of words. So the image search function gives a big hand to them. Also, the image search can help rerank the result from text search. 

2. At first, we've tried to use traditional image retrieval methods: extract key points (patches) from images and use sift descriptor. After that use K-means to generate the dictionary. And then use text search methods on them. However, there are some problems. The images are too much and the memory/disk do not allow us to build the dictionary using total dataset. We then try to do downsampling(20%) but still cost a lot of time. Also, the traditional method tends to find the same product but we actually want to search similar product.

3. Above all, we turn to use CNN for feature extraction that the vector has more semantic information and more "light" when indexing. We try to use ResNet 18 and ResNet 50. The feature vector from average pooling layer in ResNet 18 can perform well enough in our system.

## conclusion
In conclusion, we've made an intelligent search engine on the second-hand market with several novel functions. Our website can help the user to find the product more accurate and the recommendation system is sweet and friendly.
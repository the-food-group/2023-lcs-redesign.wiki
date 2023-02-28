Examples for code and explanation of each query
# Recent post
> The **blog_recent_tag_posts** function returns a sequence of blog post objects for a specified tag or tags, sorted by most recent first.

```{% set tag_posts = blog_recent_tag_posts("default", topics, 12) %} ```

From Hubspot: 

"The **blog_recent_tag_posts** function returns a sequence of blog post objects for a specified tag or tags, sorted by most recent first. This sequence of posts can be saved into a variable and iterated through with a for loop, creating a custom post listing of posts by a particular tag or tags.

The function takes three parameters. The first parameter specifies which blog to collect posts from. The value should be "default" or the blog ID of a particular blog (available in the URL of the Blog dashboard).

The second parameter specifies which tags to use, either a single tag or an array of up to 10 tags separated by commas. This parameter can use tag.slug for a particular tag from content.tag_list or accepts a lowercase hyphenated name such as "marketing-tips".  Spaces in tag names must be converted to hyphens.

The third parameter specifies how many posts are retrieved. 

The first line of the example below demonstrates how the function returns a sequence of posts by tag. The second line shows the function used to save a sequence in a variable which is then looped through. [Any blog post variables](https://developers.hubspot.com/docs/cms/hubl/variables#blog-variables) should use the name of the individual loop item rather than content.. In the example, tag_post.name is used. This technique can be used, not only on blog templates, but also regular pages. 

You can use this function as the foundation for a related posts section of an individual blog post layout. To learn more about creating a related posts section, [check out this tutorial](https://designers.hubspot.com/tutorials/creating-a-related-post-listing)."

# Popular post

> The **blog_popular_posts** function renders a set number of popular posts into a sequence.  

```{% set popular = blog_popular_posts("default", 5, topics[1]) %}```

Documentation link in Hubspot for the Hubspot Function: https://developers.hubspot.com/docs/cms/hubl/functions#blog-popular-posts

The **blog_popular_posts** function renders a set number of popular posts into a sequence. This sequence of posts can be saved into a variable and iterated through with a for loop, creating a custom post listing of your most popular posts. 

Results from this function are cached for six hours. To retrieve blog posts using HubL in a way that avoids caching, you may want to use [blog_recent_tag_posts](https://developers.hubspot.com/docs/cms/hubl/functions#blog-recent-tag-posts) instead.

In the example code below, the first line shows how the function returns a sequence. The sequence is saved as a variable, which the code below that uses to loop through the sequence. [Any blog post variables](https://developers.hubspot.com/docs/cms/hubl/variables#blog-variables) should use the name of the individual loop item rather than content.. In the example, pop_post.name is used. This technique can be used on blog templates and website pages.

# Related post
> Related posts uses the ```blog_recent_tag_posts``` to query related tagged posts by most recent

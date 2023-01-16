# instagram-clone wiki!


## Release notes:
* valpha-4.0 (tag, currently displayed in main branch)
* valpha-3.0 (tag)
* valpha2.0 (tag)

## Currently in development:
* version alpha-4.1 : using as db --> https://my-json-server.typicode.com/CristianRomero1234/instagramDb/<posts>/<1>
Gather data for 10 posts: 
10 images
10 captions
10 users

* version alpha-4.1.0.1: update font and display of text to achieve better UI

## Repo management rules from alpha-2.0 onwards:
1. After deciding on the development of a new feature, create a new branch with the name of the feature prefixed with Development-<FeatureName>.
2. Checkout Development-&lt;FeatureName&gt; locally.
3. Develop feature and or sub-features.
4. Commit final version of feature.
5. Create tag with prefix archive/Development-&lt;FeatureName&gt;
6. Pull Request from branch "Development-&lt;FeatureName&gt; to branch "Development"
7. Create tag v&lt;version&gt; from branch "Development".
8. Pull Request named v&lt;version&gt; from branch "Development" to branch "main".

## Road Map:
* Fetch from jsonplacheholder API. &lt;-- version alpha-3.0 (tag)
* Style UI to resemble a placeholder Instagram &lt;-- version aplha-4.0 (tag, currently displayed in main branch)
* Create data for populating placeholder posts &lt;-- version alpha-4.1
* Implement populating posts with data &lt;-- version alpha-4.20
* Implement "Stories Component" as carrousel of place holders &lt;-- version 1.0
* Create "Search view" &lt;-- version 1.1b1
* Integrate "Search View" to "Search icon" in "bottomNav" &lt;-- version 1.1
* Create data for populating placeholder "reels" &lt;-- version 1.2b1
* Create "Single reel view" &lt;-- 1.2b2
* Create "reels view" &lt;-- version 1.2b3
* Integrate "reels view" with "reels Icon" in "bottomNavbar" &lt;-- version 1.2
* Create "User Profile view" &lt;-- version 1.3b1
* Integrate "User Profile view" with "user Icon" in "bottomNavBar" &lt;-- version 1.3
* Create "Single Story" view &lt;-- version 1.4b1
* Implement vertical scroll of "Single Story" &lt-- version 1.4b2
* Integrate "Single Story" and vertical scroll views with "Stories Component" &lt;-- version 1.4
* Implement media query styles &lt;-- version 1.4.10
* Solve UI look and feel &lt;-- version 1.4.15
* End of Life commits (Documentation) &lt;-- version 1.4.20


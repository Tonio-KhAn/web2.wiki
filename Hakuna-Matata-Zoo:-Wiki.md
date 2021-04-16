# INFO 3602 Project: Hakuna Matata Zoo

Group Members:
* Amara Khan	-- 	816004460
* Antonio Khan	-- 	816015626
* Orrin Joseph	--  	811001486

## Project Overview
For this project our team decided on creating a website for a zoo. Zoos are numerous throughout the world and vast in organism variety. These locations are used for conservation and research centres, education awareness, as well as for business purposes (animal displays).\
Zoo’s web sites display a vast quantity of information and interactive services for the general public, such as animals that are present at the zoo and current educational events.

Websites such as these contain frequent updates on events, organisms, research, tours, displayed images and information text, post on conservational activities and much more.

Sites such as the above mentioned require an administrator for maintenance and the control of users. Users also necessary for the site would be employees of different roles that would post their respective information. And from an external perspective, the site must allow animal information searches.

The website would also contain important information such as the zoo’s animals, general information about animals, locations and events. Additionally, it will have an about us page to understand our history and assist in contacting.

## Project Team Description
The following individuals contributed towards the development and implementation of the project. Their names can be seen below:\
* Amara Khan – Undergraduate – amara.khan@my.uwi.edu
* Antonio Khan – Undergraduate – antonio.khan@my.uwi.edu – Project Lead
* Orrin Joseph – Undergraduate – orrin.joseph@my.uwi.edu 


## Website Goals
Our intended target was to develop a website for a potential zoo in the Caribbean which provides insight on animals and the locations in which they originate, shares information on events at the zoo, and familiarizes users about the general information about the zoo.\ 
We also aim to attract a wide demographic of visitors – because who doesn't love animals? – through the use of dynamic imagery and rich content, all presented in an aesthetically pleasing user interface.\
We hope that after browsing our website, the user would have learned something new about animals and possibly grown a bit of intrigue or interest about wildlife.


## Content Structure
The website’s content structure, or information architecture (IA), comprises various parts and illustrates the hierarchy and size of our website content.

### Site Map
The site map can be seen below:

* Home
* *  About
* * * Contact
* * * Staff
* *  Animals
* *  Events
* * * Hakuna Matata Festival
* * * Kids Day Out
* * * Wildlife Conservation March
* * * Miscellaneous
* *  Information
* * * Animal Information
* * * Locations





### Content Type
A website can contain many distinct types of content. For the purposes of our project, we created the following content types:
* Animals
* Animal Information
* Locations
* Events
* Pages (timeless content)

### Page Templates
A page template is a specific layout of information. Our project implemented a variety of templates. These can be seen below:
* Home
* Animals/Locations/Animal Information/Events (Archive)
* Animal (Post)
* Location (Post)
* Animal Information (Post)
* Event (Post)
* About Us
* Contact


## Website Design
For the design of the website, many themes were assessed and compared. After a thorough search, a group decision was made. The theme used for the website’s design was “Advanced Pet Care”.

Despite not having a rating, it has been frequently downloaded (sometimes over 200 downloads daily). A link to the Wordpress theme can be found here.

Our rationale behind choosing this theme was firstly its appropriateness to the topic of choice. Secondly, the use of warm colours:

* Orange\
An energetic and warm color which brings the feelings of excitement. By combining the power of red and friendliness of yellow, feelings of motivation, enthusiasm, and love for life are said to be experienced. This is typically used to express feelings of adventure and creativity.


* Green\
Often called the color of nature, balance, and harmony, green brings calming and renewing feelings. In addition, it is a sign of growth and has more positive energy than most other colors, despite its often association with materialism. Design in green colors perfectly suits the products connected with nature.

## Functionality
### Queries
The custom queries were used on the following pages:
* Home


* Miscellaneous\
`<?php`
    `$eventposts = new WP_Query(array(`
        `'posts_per_page' => 3,`
        `'post_type' => 'event',`
        `'category_name' => 'miscellaneous'`
    `));`
`?>`

* Hakuna Matata Festival\
`<?php`
    `$eventposts = new WP_Query(array(`
        `'posts_per_page' => 3,`
        `'post_type' => 'event',`
        `'category_name' => 'hakuna-matata-festival'`
    `));`
`?>`

* Wildlife Conservation March\
`<?php`
    `$eventposts = new WP_Query(array(`
        `'posts_per_page' => 3,`
        `'post_type' => 'event',`
        `'category_name' => 'wildlife-conservation-march'`
    `));`
`?>`

* Kids Day Out\
`<?php`
    `$eventposts = new WP_Query(array(`
        `'posts_per_page' => 3,`
        `'post_type' => 'event',`
        `'category_name' => 'kids-day-out'`
    `));`
`?>`

* Animal\
`<?php`
`$relatedLocation = get_field('locations');`
`$theme = get_field('color', $relatedLocation[0]);	`


`$pageBannerImage = get_field('theme_image', $relatedLocation[0]);`
`?>`

* Animal Information\
`<?php`
`$relatedLocation = get_field('locations');`


`$pageBannerImage = get_field('theme_image', $relatedLocation[0]);`
`$theme = get_field('color', $relatedLocation[0]);		`

`$homepagePosts = new WP_Query(array(`
    `'post_type' => 'animal',`
    `'meta_query' => array(`
        `array(`
            `'key' => 'related_animal_information',`
            `'compare' => 'LIKE',`
            `'value' => '"' . get_the_ID() . '"'`
        `)`
    `)`
`));`
`wp_reset_postdata();`
`?>`

### User Roles
The following user roles were created on the website:
* Admin\
Has full access, no restrictions.


* Event Coordinator\
Has restricted access and is responsible for creating and managing the event post type.


* Zoologist\
Has restricted access and is responsible for creating and managing the animal-information, animal and location post type.


* Zoo Keeper\
Has restricted access and is responsible for creating and managing the animal post type.

## Search
The search feature is fully functional but, the live feature was unable to be implemented.

## Hosting
Our project was hosted on http://hakuna.infinityfreeapp.com/ using a free sign up account. The custom post types were also uploaded to the mu-plugins folder.

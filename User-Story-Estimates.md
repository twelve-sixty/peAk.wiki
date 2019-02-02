Time estimate: 1-5 (1 is least time-intensive, 5 is most time-intensive)

# Users

As a user, I want to see the groups of people attending meetups at a specific resort. 
* Technical approach:
    * Receive back group data from backend
    * Populate recycler / list view with that data
* Time estimate: 
    * 2/5

***


As a user, I’d like to pick a particular kind of group with which to attend meetups so that I can enjoy the slopes with people who have common interests.
* Technical approach :
    * Check box to filter categories for users
    * Only rendering groups based on category preferred
    * Can either toggle categories in the account page, or… 
    * Can toggle categories in the group page and refresh the recycler view
* Time estimate: 
    * 3-4/5

***

As a user, I want to be able to message other group mates so that I can coordinate trip details with other users. 
* Technical approach: 
    * Text box to enter text into a chat portal in the group page
    * Group history will exist in one’s account page 
        * Users can view chat portals after selecting groups in their history
* Time estimate: 
    * 3/5

***

As a user, I’d like to be able to join a group at any time so that I can plan ahead or spontaneously join a group that day on a mountain. 
* Technical approach: 
    * Join button that the backend uses to inserts user into that group
* Time: 
    * 1/5

***

As a user and as an owner of a group, I want to be able to remove people from my group if they are misusing the app. 
* Technical approach: 
    * Providing group creators admin privileges 
    * Giving them a delete button to remove users abusing the app
* Time: 
    * 3/5

***

As a user, I want to see all of the available locations at which I can attend meetups. I want to know all of the resorts that are stored in the app’s database wherever my starting location is. 
* Technical approach: 
    * Taking all of the resorts from the backend and populating our right slider menu. 
    * From that menu we will be able to render specific resorts and groups going
* Time: 
    * 3-4/5

***

As a user, I want to be able to see who is in the group that I am joining. 
* Technical approach: 
    * Populate the right slider with names of group mates 
    * Click on those group mates names and see their profile with the profile picture (Stretch goal)
* Time: 
    * 1-2/5
    * 3-4/5 with images

***

As a user, I want to know about mountain conditions at each resort so that I can be informed about viable days to meet up with other skiers and snowboarders.
* Technical approach: 
    * Backend python server will supply us with weather data and we will render that information on the resort detail view
* Time: 
    * 1/5

***

As a user, I want to have access to a resorts website page so that I can gather further information about my resort of interest. 
* Technical approach: 
    * Backend will provide url in the resort data model (hard coded)
    * We will provide that on the frontend
* Time: 
    * 1/5

***

As a user, I want to have some form of navigation besides the back arrow. I want to have a nav that will take me to any other spot in the application. 
* Technical approach
    * Creating left sliding menu that stays consistent wherever we are in the application. 
* Time: 
    * 2/5

<br/>

# Developers

As a developer, I want a responsive app so that it works on all devices. 
* Technical approach: 
    * Regardless of screen size, spacing maintains itself
    * Make sure that this fits across multiple phone screens
    * Tablet will be stretch goal. 
* Time: 
    * 3/5

***

As a developer, I would like our app to be visually pleasing. 
* Technical approach: 
    * Deciding on a theme
    * Deciding on a color scheme
* Time: 
    * 1/5

***

As a developer, I want my users to have access to secure accounts. 
* Technical approach: 
    * Create a login and signup activity; python backend develops auth and security
* Time: 
    * 1-2/5

***

As a developer, I want my user experience to be fluid and intuitive for my users. 
* Technical approach: 
    * Storyboarding, wire framing, and following sound design principles
* Time: 
    * Addressed by hitting all other user stories (inherent to development of frontend)

***

As a developer, I want to retrieve data about weather, resorts, groups, and individuals from our restful API backend created by our python teammates.
* Technical approach: 
    * Determine shape of data models with python backend
    * Make calls to restful API and receive back JSON objects with the data that we want
* Time: 
    * 2/5 — will need to map this out with python team

***

As a developer, I want to use our restful API backend for data persistence. 
* Technical approach: 
    * Coordinate structure of data with python backend team. 
    * Pass objects back to backend and let the python team handle data persistence
* Time: 
    * 2/5 — will need to map this out with python team

***

As a developer, I want to cache the groups that we are a part of if we do not have internet access. 
* Technical approach: 
    * Using room database to store a small subset of relevant data locally
    * Pull from cache when we don’t have internet 
* Time: 
    * 2-3/5

***

As a developer, I want to dynamically populate a right swipe menu with resort, group, and user account information.
* Technical approach: 
    * Each level of the app will have it’s own icon specifying what the right swipe menu will have
    * We will populate the right swipe menu with relevant resort, group, and account information
* Time: 
    * 3-4/5

***

As a developer, I want to have one of my teammates perform a code review before merging to our development branch.
* Git workflow that we will follow: 
    * Pull new feature branches off of a development branch
    * Merge feature branches to the development branch 
    * If the development branch gets updated and we need those new features right away on our own feature branch, pull development updates into our current feature branch immediately
    * Once development is in a working state, we will decide as a team to merge development up to master. 
    * We will not pull from master when making feature branches 
    * We will deploy from master



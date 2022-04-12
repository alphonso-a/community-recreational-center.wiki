### Queries and Plugins

The website is powered by multiple queries and plugins to provide customized user output. 

#### Homepage

The homepage is consists of two queries and one plugin:

##### Queries

1. A custom query used to display the most recently-posted upcoming event as well as a link to its details. The custom query returns the first post with an event date greater than the current date. If there are no upcoming events (the query results are empty), the homepage output would notify the user as such.

2. The default query was edited to display three of the four custom post types (game, routine, event) as well as regular posts on the homepage.

##### Plugins

1. The 'Login Logout Register Menu' plugin was used to display custom links via the navbar to login, logout and register to the website. These custom links would only display if certain criteria were met.

#### Sidebar

The sidebar consists of one plugin:

##### Plugins

1. The 'Posts in Sidebar' plugin was used as widget to display all posts, including posts from custom post types, in the sidebar.

#### Comments Page

The comments page consists of one query:

##### Queries

1. A comments query which displays the comments the user has submitted to all posts types.

### User Roles:

Four user roles were added to the website, Event Moderator, Event Sponsor and Facility Moderator. The event and facility moderators are granted full permissions with respect to each of their custom post types, event and facility. The Event Sponsor has additional permissions from its moderator counterpart, with extra permissions provided to edit, create and delete regular posts.

### Search:

The search functionality was fully implemented and facilitates instant search results.
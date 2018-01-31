## Welcome to the wnuv-gh-users wiki!

A web application in Angular 5.2 that consumes Github API

# Requirements:
1. There must be a search bar to let the user search by username (login name)
1. After the search is completed, the application displays the list of users along with their avatar and their username on the same page
1. When a list item is clicked, the application navigates to a new page that displays a simple list with all the user 
 details.
1. The new page will also display the list of the user's repositories and followers.
1. The application has to be responsive and optimized for mobile
1. Documentation on how the application works and how to set up and build the project must be provided
1. The search input does the searching as you type (See google search as an example)
1. There is animated transition between pages
1. The application supports theming and can easily be switched between themes
1. The application style is built using Bootstrap v4
1. All pages' URL is reusable - meaning it can be copied and pasted on different browser and still shows the same result

# Technical Design
![Overview Diagram](https://raw.githubusercontent.com/david-salvador/wnuv-gh-users/master/src/assets/documentation/overview01.png)

## HomePage
This Container element includes a 
1. search bar to let the user search by username (login name)
1. list of users along with their avatar and their username on the same page

When a list item is clicked, the application navigates to a new page that displays a simple list with all the user 
 details.

### Component userSearchBar
In order to allow to search while typing on the userSearchBar, keyup events are channeled through streams to declare behaviours that do not overload nor generate failed searches.

`

    Observable.fromEvent(this.textInputElement.nativeElement, 'keyup')

    .pipe(
        map((e:any) => e.target.value),
        filter((text:string) => text.length > 2),
        debounceTime(200),
        tap((text:string)=> this.search_text_query.next(text))
    ).subscribe()

`
The resulting Observable (rxjs stream) is mapped to a stream of text values of the input text field, of which only values with more than 2 characters are considered values worthy of consideration, and thus the filter operator is piped in.

Only when the user has remained 200ms without modifying the input field, to provide a sense of interactive responsiveness, we allow new values to go through. This is also to avoid converting into actual server requests values which are not intended to be actual requests.

Only the remaning stream values are side-effected into web api requests, delegated into the HomePageService to remove logic from visual container elements. (See HomePageService below)


## UserDetailsPage



## HomePageService




## UserDetailsPageService

## GithubService






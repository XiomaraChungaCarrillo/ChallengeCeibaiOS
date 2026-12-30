# User directory & publications

An early native iOS coding challenge. Browse a list of users, filter by name and open a selected user's publications.

**Swift · UIKit · Alamofire · CocoaPods · iOS 15.5+**

## Run locally

1. With Xcode and CocoaPods installed, run `pod install` from the directory containing the [Podfile](Podfile).
2. Open [ChallengeCeibaiOS.xcworkspace](ChallengeCeibaiOS.xcworkspace) so Xcode includes the Pods project.
3. Select an iPhone simulator and run the app. Loading users and publications depends on the remote service.

## Code tour

- [User list and search](ChallengeCeibaiOS/Presenter/ListAppUsers/Controller/ListAppUsersViewController.swift) — search bar events, table rows and navigation by user ID.
- [Publication detail](ChallengeCeibaiOS/Presenter/Publication%20Details/Controller/UserPublicationsListViewController.swift) — displays the publications passed from the directory.

## Check the user flow

| Action | Expected behavior |
| --- | --- |
| Enter part of a name, then remove a character | Matching users can reappear as the query broadens. |
| Enter a name with no matches | The empty state is visible. |
| Clear the query | The full directory returns. |
| Open a result after filtering | Publications belong to the selected user. |

These are manual acceptance checks. To investigate search issues, compare the original service response with the currently visible rows.

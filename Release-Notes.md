### Version folders-1.0.7 (September 8, 2015)
#### Story
* [DIG-128] - Allow user to save results into folders
* [DIG-634] - Home and Saved Queries navigation links need link indicator transition

#### Sub-task
* DIG-543] - Create folders endpoint
* DIG-621] - create module for making elasticsearch queries from angular

#### Bug
* [DIG-608] - notifyapp config should not hard-code protocol
* [DIG-614] - details view images overlap on Firefox browser
* [DIG-617] - fix express.js endpoint deprecated function calls
* [DIG-625] - Removing the Breadcrumb for a Related Image Search Does Not Remove Its Icon under Filters
* [DIG-626] - Search in autonomy app seems random
* [DIG-628] - autonomy data missing: authors with no papers
* [DIG-630] - notify broken on digapp
* [DIG-654] - details view of digapp shows blank folders view
* [DIG-655] - folder detailed view has no data
* [DIG-657] - server routes broken in folders branch
* [DIG-658] - new results from notification not emphasized in folders branch

#### Task
* [DIG-129] - Implement integer range widget
* [DIG-224] - License and copyright info
* [DIG-582] - updates to dig build, release, and deployment scripts
* [DIG-629] - enable and deploy multiple apps single EC2 vm
* [DIG-636] - DIG code cleanup

#### Improvement
* [DIG-264] - move application filter configuration json to separate file
* [DIG-433] - Launch DIG with query
* [DIG-627] - Define facet for author names
* [DIG-656] - modify configuration for patents demo* 

### Version 1.0.6 (June 24, 2015)

#### Story
* [DIG-339] - Schedule Saved Queries--Execution and Notification

#### Sub-task
* [DIG-394] - Create module to view a user's folders
* [DIG-395] - create folder view
* [DIG-396] - add html and logic to add items to folder
* [DIG-440] - Execute a saved query offline
* [DIG-441] - create notifications
* [DIG-442] - create a saved query execution daemon
* [DIG-443] - modify user interface with notifications
* [DIG-500] - modify saved queries to save ElasticUI data
* [DIG-501] - change database schema for saved queries
* [DIG-503] - add logging to application which executes SSQs
* [DIG-512] - add hourly option for SSQ/notifications
* [DIG-528] - create REST endpoints for user->query->notification management
* [DIG-545] - Rearrange search layout
* [DIG-547] - Re-add notification frequency dropdown
* [DIG-603] - Install and configure ApacheDS server

#### Task
* [DIG-26] - Design style tile
* [DIG-29] - Create User Personas
* [DIG-31] - Conduct User Inteviews & Task Analysis
* [DIG-157] - deploy the app to a web hosting service.
* [DIG-570] - restructure dig source code
* [DIG-571] - migrate saved queries from mongodb to mysql
* [DIG-572] - update npm modules
* [DIG-573] - create docker image and schema configuration for mysql

#### Improvement
* [DIG-252] - Show image filter in breadbox
* [DIG-431] - Save Blur Images flag in user profile
* [DIG-432] - Put commas in results count
* [DIG-502] - refresh user notification count
* [DIG-552] - Add element to emphasize new notification records
* [DIG-581] - Add username-route logging to server-side

#### Bug
* [DIG-458] - Details and gallery views broken after running saved query
* [DIG-499] - Add username check to query update and delete routes
* [DIG-548] - Navbar refreshes when state changes
* [DIG-551] - rename date fields in UI
* [DIG-553] - Sometimes all records in a notification are emphasized
* [DIG-554] - Cannot update a saved query
* [DIG-555] - new notification records were not emphasized
* [DIG-556] - digapp crashed at sunday midnight
* [DIG-569] - update styling of notifications
* [DIG-574] - create docker image for notifyapp






### Version 1.0.0 (April 24, 2015)
* [DIG-498] - Remove phone number filter

### Version 1.0.0-3 (April 17, 2015)
* [DIG-390] - Save a DIG Query
* [DIG-297] - Temporal filter and sort
* [DIG-341] - Temporal filtering
* [DIG-324] - "Missing" option for all filters
* [DIG-349] - Indicator of data freshness
* [DIG-385] - Add User Accounts 
* [DIG-329] - Filter by site
* [DIG-212] - Add a filter to show only ads with images
* [DIG-368] - Add date to details page
* [DIG-358] - bread box items should wrap and start a new row
* [DIG-365] - Incorrect lucene syntax hangs DIG app
* [DIG-381] - Keywords with backslash hang the GUI
* [DIG-369] - Need to access ad URI from the GUI

### Version 0.9.0 (March 5, 2015)
* [DIG-296] - Improved search Syntax
* [DIG-217] - add elasticsearch term highlighting to results
* [DIG-300] - Search query text bolded in search results (duplicate of DIG-217)
* [DIG-203] - add capability to switch between list and image gallery views
* [DIG-355] - Display software version number in user interface
* [DIG-231] - Add configuration capability to switch between blurred and non-blurred
* [DIG-149] - Returning to the Results view loses the scroll position
* [DIG-233] - Some buttons show outline when clicked
* [DIG-246] - Investigate adding types to euiConfigs mapping
* [DIG-257] - Results display overlaps with filter column
* [DIG-258] - Other gallery thumbnail images not blurred in details view
* [DIG-259] - Initial image not consistently the first image displayed in details view
* [DIG-265] - Image similarity search button not in list/gallery view
* [DIG-267] - Preserve which result was previously opened in gallery view
* [DIG-292] - Add ability to collapse ad in gallery view

### Version user-pilot-q1-2015 (January 28, 2015)
* [DIG-107] - add/remove filters (bread box)
* [DIG-127] - Search results navigation
* [DIG-161] - Image similarity query
* [DIG-39] - Main Search Feature
* [DIG-109] - collapse/expand filter category
* [DIG-38] - Display basic search results from Elastic Search
* [DIG-230] - Blur images (CSS approach)
* [DIG-143] - Add thumbnail pictures to title results
* [DIG-184] - reset query
* [DIG-199] - Cities are two words, should be one in filter
* [DIG-202] - changing text query causes checked filters to disappear
* [DIG-207] - implement link to display more checkbox filters
* [DIG-211] - create new config variables
* [DIG-227] - enable cors on digapp
* [DIG-241] - Add 'Clear All' button
* [DIG-139] - Paging content should not be visible with fewer than one page of results.
* [DIG-144] - expand/collapse of results sometimes jumps
* [DIG-146] - Image thumbnail strip moves when viewing pictures of different sizes
* [DIG-147] - Listing detail view does not always open at the top of the listing
* [DIG-150] - Pressing Enter in an empty Search field resets the view
* [DIG-158] - Two copies of ElasticUI.js are injected into index.html
* [DIG-186] - Initial results displayed before query has completed
* [DIG-192] - Problem with checkbox filters
* [DIG-201] - Search results sometimes inconsistent with text query
* [DIG-213] - App always does an initial load of all records
* [DIG-214] - Expanded ad should roll-up on a next or previous page or filter, etc.
* [DIG-219] - Phone number not shown when an ad has multiple phone number entries
* [DIG-221] - UI should return to list view when query is updated
* [DIG-222] - Most attributes not shown when they have multiple values
* [DIG-242] - Search in the DIG app is not producing the correct results
* [DIG-243] - DIG MRS freezes when you clear the search bar
* [DIG-244] - MRS affiliation facet does not appear in the display
* [DIG-247] - Multiple cities not handled correctly

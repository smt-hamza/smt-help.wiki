# Overview

Goal of the project is to implement a delightful WYSIWYG editor for uploading articles to the Small Teaser API. 
The editor should be easy to use with a clean & simple design. An existing example of such an editor can be found on medium.com


# Functionality

When the editor initially loads, it should show a blank page, with placeholders for the 2 mandatory sections 'title' and 'content'.

Users can perform the following actions:

### Set article title

The article title is mandatory and displayed at the top of the article	
	
### Set article content

The article content is modular, meaning that it consists of different modules, each with it's own data and settings (options).

We will support the following modules:

    1. TEXT
        contains markdown formatted text. Each TEXT module represents 1 paragraph.
        Text can be entered directly in the editor. When the user selects text, a toolbar will be shown, allowing the user to apply markdown formatting

    2. IMAGE
        when a user wants to add an image, we will display a dialog box, with 2 options 'Search Images' and 'Upload Image'
        After uploading or selecting and image, it will be displayed in the editor
        Next, when the user clicks on or hovers over the image, the toolbar will be shown, allowing the user to select display options
        The supported display options are 'Full Page', 'Half Page left alligned' and 'Half Page right alligned' 
        Furthermore the toolbar should have an option to open the image crop dialog box

    3. VIDEO
        When a user wants to add a video, we will display a dialog box where he can add a youtube or vimeo URL
        After entering the URL, the video will be displayed in the editor
        Next, when the user clicks on or hovers over the video, the toolbar will be shown, allowing the user to select display options
        The supported display options are 'Full Page', 'Half Page left alligned' and 'Half Page right alligned' 
				
    4. QUOTE
        when a user wants to add a quote, we will display a dialog box where he can add the quote content and author
        After adding the quote, it will be displayed in the editor

    5. SPACER
        when a user wants to add a spacer, it will immeditaly be added to the editor.

    6. ADVERT_SPACE
        when a user wants to add an advert space, we will display a dialog box where they can select the type of advert to add
        After adding the advert, it will be displayed in the editor
        Next, when the user clicks on or hovers over the advert space, the toolbar will be shown, allowing the user to open the dialog box in order to change the type of advert

    7. SOCIAL_ICONS
        when a user wants to add additional social icons, they will immeditaly be added to the editor.
        Next, when the user clicks on or hovers over the social icons, the toolbar will be shown, allowing the user to disable / enable specific social icons
			
Notes:

* All modules (apart from text) should be draggable.
* When a module is selected, the toolbar should display the option to remove the module from the editor		
* Whenever a new module is added or an existing module is changed, it should save a draft on the server		
	
### Set article metadata	

When the user finishes publishing the article, he will press 'Publish', which will open a new dialog box to set the article metadata. The initial publication metadata will be extracted from the text by the server but can be overridden by the user.

The following metadata can be set:

    1. teaser text
        the teaser text is a short summary of the article, aiming to seduce the reader to read the full article. It is used when sharing the article on social media, when displaying the article in the articles feed or as a description of the article in search engines

    2. tags
        tags help to categorize the article, making it easier to search and to propose related articles

    3. share image
        the share image is the image that will be used for sharing the article on social media and by search engines. The user should be able to modify the image (ie search for existing images, upload a new image or crop the image)

    4. language
        the language the article is written in.

    5. allowed In Publications
        a checkbox which indicates whether the article can be pushed to publications. When this checkbox is checked, the article will be offered to related magazines (based on tags) increasing the pottential reach and earnings of the article. When this checkbox is un-checked, the article will only be published with Small Teaser branding.

    6. author
        the author of the article. By default this will be the contributor of the article but the user should be able to change this. When changing this the user can either search for a registered user or in case the user is not registered, the user can add the author's full name, bio and picture.

    7. series
        a series is a way to link multiple articles together (all articles with the same series are considered related). The series is a search field (with dropdown) but when no series exist with that name, it will create a new series

# Styling
	
The editor consists of the following components:
	
* Page header

    The page header will contain the Small Teaser logo on the left and (hamburger) menu items on the right.
    When the editor is loaded from within a publication, the page header will be styled according to the publication theme and with the publication logo
	
* Content editor

    The content editor is the main component consisting of a title section and a content section. The content section has toolbars and dialog boxes for adding and modifying modules
			
* Metadata editor dialog box

    Once the content editing has been finished a dialog box for setting metadata should be offered

* Page footer

    The page footer will contain links to terms, ...
				
Note:
    The max width of the content editor is 750 px
	
		
# Theme support	
	
The editor can be loaded in 2 ways:

* Small Teaser branded: when the user contributes an article from within Small Teaser, the clean Small Teaser branding is used.

* Publication branded: when the user contributes an article from within a publication, the publication branding is used for the page header and footer and for the content styling

# Responsiveness

Since >50% of our users are on mobile devices, the editor should be responsive. When editing on mobile devices some options will be disabled (i.e. images and videos will always be full-page)


# i18n

As a general rule, all static text should be externalised in a resource bundle for easy language selection


# Development Phases

The following components will need to be developed:

* wireframes

* setup project structure

* page design

* main editor component

* toolbars	

    text toolbar

    image toolbar

    video toolbar

    advert space toolbar

    social icons toolbar

* dialog box components

    image dialog box

    video dialog box

    quote dialog box

    advert space dialog box

    social icons dialog box	

* metadata dialog box

* API invocations

# To be determined

* Technology dependencies:

    JS framework 	(Angular 2, react, backbone, jquery, ...)

    Text Toolbar 		(https://yabwe.github.io/medium-editor/)

    Other toolbars

    Dialog box 

    Image upload 		(http://tutorialzine.com/2013/05/mini-ajax-file-upload-form/)

    Image crop 			(http://odyniec.net/projects/imgareaselect/)

    API invocation
		
* Who does what		
	
    Mark
	
    Steven
	
    Tom
	
    Stijn


# References

http://medium.com
https://medium.engineering/why-contenteditable-is-terrible-122d8a40e480#.n22yat3jr
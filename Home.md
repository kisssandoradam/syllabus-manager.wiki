# Welcome to the Unideb Syllabus Manager Portlet wiki!

## portal-ext.properties
Put these lines into portal-ext.properties in the root of Liferay installation. If the file doesn't exist, create it. (source: https://web.liferay.com/community/forums/-/message_boards/view_message/42954133)

`browser.launcher.url=`

`hibernate.hbm2ddl.auto=update`



## Setting up roles and permissions
1. Create a new **Site Role** at _Control Panel -> Users -> Roles -> Add -> Site Role_.
1. In the opening window fill out the form. It is enough to fill out the following field: `Name: Syllabus Manager`
1. Save the form.
1. From the list of the roles find the newly created Syllabus Manager role. Press the corresponding _Actions -> Define Permissions_ button.
1. In the left side menu select: _Site Administration -> Content -> Curriculum Admin_
1. Check in everything.
1. Press the Save button at the bottom of the page.

## Setting up logging
1. Navigate to Control Panel -> Configuration -> Server Administration.
1. Select "Log Levels" tab.
1. Select "Add Category".
1. Fill the form using the following inputs: "Logger Name" -> "hu.unideb.inf", "Log Level" -> "ALL".
1. Press the Save button.

## Workflow handling
By default a syllabus becomes Approved, because Liferay doesn't automatically enable the workflow handling for this portlet. To enable it do the following steps:

1. In the left side menu select the site name (Liferay)
1. Configuration
1. Workflow Configuration
1. In the list edit "model.resource.hu.unideb.inf.model.Syllabus" and set workflow to "Single Approver (Version 1)"
1. Press Save button and add a Syllabus to see what happens.
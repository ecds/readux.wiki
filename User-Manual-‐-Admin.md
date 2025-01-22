*This document is under construction. We will add sections as we go.*

# User Manual for Readux Admin

## How to access the admin sections of Readux

Readux has two admin sections: the Readux admin, and the Wagtail content management system (cms). You can access the Wagtail cms at the url `/cms` after your Readux url.  You will have to login to the admin with an admin approved account.  This is the same login as for the Readux admin pages at `/admin` after your Readux url.

> For example:  myreaduxsite.org/cms and myreaduxsite.org/admin

The Readux admin `/admin` is used to ingest volumes, sort and create collections, and manage users.

The Wagtail cms `/cms` is used to organize the menus and choose and design the public-facing pages.

## How to set the main menu.

The main menu for Readux is set through the Wagtail cms.  Go to your url + `/cms` and login.

In order to set the main (header) menu, you have to both promote the pages and add them to the menu.

### Promoting the page:

First, go to "Pages" in the Wagtail side menu. Then select a page that you want to add to the main menu. Navigate to the page with the right arrows, and then click the pencil icon to edit the page.

![choose-a-page](https://github.com/user-attachments/assets/b235e2fa-8e7c-4d9e-b378-390bcdb94680)

Then click on the "Promote" tab at the top of the page edit screen (to the right of "Content").

![page-promote](https://github.com/user-attachments/assets/17673cf5-a379-4c0f-8e56-9fedc64faa23)

On the "Promote" tab, scroll to the bottom and check the check-box "Show in menus".

![show-in-menus](https://github.com/user-attachments/assets/82df3fbb-6f76-4de3-9ade-9146a3f328e9)

After selecting the check box, make sure to select "Publish" and publish this change. Do not just save as a draft.

![publish](https://github.com/user-attachments/assets/fd36214c-dc40-48e7-a4b0-592a0f1e0ef9)

### Creating the menu:

After you have checked and promoted the pages that you want to show in the main menu (be sure to do this for each page), navigate to Settings => Main menu in the Wagtail side menu, and select "Main menu".

![navigate-to-main-menu](https://github.com/user-attachments/assets/058f5d41-154a-4286-b725-d599c3f358fe)

Select the "Add menu item" button at the bottom of the of the "Main menu" screen.

![add-menu-item](https://github.com/user-attachments/assets/ce264ebd-2e82-4fd1-b5ea-fb015ca84f06)

Under "Link to an internal page" select the "Choose a page" button.

![link-to-page](https://github.com/user-attachments/assets/3264ca93-06f6-46f4-a76d-30778e0a7457)

After you choose your page, you should see its title show up in the list on the "Main menu" page.  Do this for each page you want in your menu, and then click "Save" at the bottom.  You have a menu!

![menu-example](https://github.com/user-attachments/assets/9993305f-d24c-4b27-9d1d-9b2c117e6dd3)

### Creating a sub-menu:

If you have multiple pages that you want to show as a sub-menu under one item in the main menu, you have to follow a few steps under pages and then "Main Menu". First, go to "Pages" in the Wagtail side menu. Then select your Root page, and create a child page. This page will be the header label in the main menu for your sub-menu.

![add-a-child-page](https://github.com/ecds/guide-images/blob/master/child-page.png?raw=true)

Choose to create a "content page".

![choose-content-page](https://github.com/ecds/guide-images/blob/master/content-page.png?raw=true)

Enter the title for this page. You only need a title, as this will not be a navigable page. It will only be a header under which your child pages will be in a dropdown. Make sure to go to "Promote" and check the box for "Show in menus" and then publish.

![enter-title-information](https://github.com/ecds/guide-images/blob/master/title-the-page.png?raw=true)

Go to Settings => Main menu in the Wagtail side menu, and select "Main menu". Select the "Add menu item" button at the bottom of the of the "Main menu" screen. Under "Link to an internal page" select the "Choose a page" button. Choose the page you just created. Make sure that the "Allow sub-menu for this item" is checked. Save the menu.

![add-header-page-to-main-menu](https://github.com/ecds/guide-images/blob/master/add-to-menu.png?raw=true)

Navigate back to "Pages" in the Wagtail side menu. Now go to the page you just created. Create a "Child page" under this page. Enter any content you want in this child page.  Make sure to go to "Promote" and select "Show in menus" and then publish when you are ready. Create as many child pages as desired under your new header page. Once they are all saved, they will show up in the dropdown menu!
<br/>**Note** - if you already created the pages, and need to move them under a header page, you can select "More" and then "Move" under the page name in the Wagtail Pages menu.

![add-child-pages-under-header-page](https://github.com/ecds/guide-images/blob/master/add-child-pages.png?raw=true)

Dropdown menu:

![dropdown-menu](https://github.com/ecds/guide-images/blob/master/dropdown-menu.png?raw=true)


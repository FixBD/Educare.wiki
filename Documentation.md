# Documentation

>###  From your WordPress administration panel go to Plugins > Installed Plugins and scroll down until you find Educare. You will need to activate it first (Skip this, if u'r already activated). After activated the plugin, you can see Educare icon appears into menu bar. Go to Educare > Settings to configure it.

### How to use the plugin

This plugin is set up everything clearly and simply. So, you can easily manage this plugin features. Currently, there are six main Features available for Admin:

1. View Results
1. Add Results
1. Import Results
1. Update Results
1. Grading Systems
1. Settings Results

Also, there are Two (2) Features available for Users/Students:

1. Front end Search forms (user can find her results)
1. Front end results table (user can view her results)

### Admin features

## 1. View Results

> **Admin menu > Educare > View Results**

There are lots of options to find students results. You can view results by Class, Exam, Year. And short results by Asc or Decs. For this, you need to change that options. Also, You can view all the results at a same times. For view all results, keep entire options by default and click View Results button. That's it!

## 2. Add Results

> **Admin menu > Educare > Add Results**

Notes: Please carefully fill out all the details of the form. If you miss one, you may have problems to see the result. So, verify the student's admission form well and then give all details here. All (Class, Exam, Roll No, Regi No, Year) fields are required.

## 3. Import Results

> **Admin menu > Educare > Import Results**

Please carefully fill out all the details of your import (.csv) files. If you miss one, you may have problems to import the results. So, verify the student's admission form well and then give all the details in your import files. Required field are: Name, Roll No, Regi No, Exam, Class and Year. So, don't miss all of this required field!

If you don't know, how to create import files. Please [download](https://github.com/fixbd/Educare/assets/files/import_demo.csv) demo files for better understanding.

This is an auto generate  .csv file for import demo, based on users current settings (Subject, Exam, Extra field...).
If problem to download the flies, you can manually get this file in plugins dir: Educare/assets/files/import_demo.csv

Notes: Files must be an .csv extension for import the results.

## 4. Update Results

> **Admin menu > Educare > Update Results**

Here admin can update/edit/delete the students results that was previously added.

## 5. Grading Systems

> **Admin menu > Educare > Grading Systems**

Here you can change your custom results system. Also, you can change or add your country's result rules by code, Educare provides some powerful functions to manage or add custom result rules based on your demand. If you don't khow, How to add custom results rules? Visit the [Educare support](https://wordpress.org/support/plugin/educare)  forum to add your custom rules.

In the preview version of Educare, admins can add results with only one (default) grading system. Now by adding (v1.2.0+) this feature admin can add his country result system/rules. So, <strong>Using this feature you (admin) can add, modify, manage or automatically calculate any type of result based your country or demand<strong>. Eg: India, Bangladesh or US result GPA (CGPA) and calculation methods/rules are different. So, maintaining a defined result using one rule is a bit tricky. The result rule feature solves this problem. If you manage results for Indian students, you can add Indian grading system or rules. Also, you can add Bangladesh or US grading system in the same way. We know, it's a bit difficult. Please share your experience while using these features to improve Educare.

## 6. Educare Settings

> **Admin menu > Educare > Settings**

Here you can see two sections. One is for Add Content and another one is Settings.

**Add Content:**

> 1. Add/Update/Delete Class
> 1. Add/Update/Delete Subject
> 1. Add/Update/Delete Exam
> 1. Add/Update/Delete Year
> 1. Add/Update/Delete Extra field

**Settings**

> Here you can change or disable Educare default settings.

* **Page Setup:** 
Inter your front end results page slug (Where you use `[educare_results]` shortcode in your editor, template or any shortcode-ready area for front end results system). Don't need to insert with domain - http://xxxxx.com/results. Only slug will be accepted, for exp: results or index.php/results.

* **Display:** 
Here you can change or disable Front End Typography of - Name, Roll Number and Reg No

* **Delete confirmation:** 
Anable and disable delete/remove confirmation

* **Guidelines:** 
Anable and disable guide/help messages
*Recommend: You can keep anabled **Guidelines** to get help pop-up messages. It's help you to know - How to use the the plugins (Educare).*

* **Students Photos:** 
Show or Hide students photos

* **Auto Results:** 
Automatically calculate students results status Passed/Failed and GPA

* **Advance Settings:** 
Anable and disable Advance/Developers menu. Note: it's only for developers or advance users

* **Automatically Delete Subject:** 
Automatically Delete Subject from Results Table When You Delete Subject From Subject List?

* **Delete and Clear field data:** 
Tips: If you set No that's mean only field will be delete. And, if you set Yes - clear field data when you delete any (current) field. Delete and Clear field data?

### User/Students Features
## 1. Front end results table

> There are a shortcodes `[educare_results]` that you can use in your post editor or any shortcode-ready area for display front end results system. Mor info given at shortcode sections.

## Shortcodes

> Currently there are only one shortcodes available that you can use in your (WP) post editor, template or any shortcode-ready area..

**`[educare_results]`**

You need to add `[educare_results]` shortcode in editor, template or any shortcode-ready area for front end results system. This shortcode display search form and results table. So, users/students can easily find and view there results.

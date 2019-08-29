### Advanced Custom Fields
To connect the code with the WordPress admin panel, the [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/) plugin was used.<br/>
Content of the custom fields can be changed by navigating to the appropriate page on the WordPress admin panel, scrolling until you see the custom field, making sure the field is enabled (checkbox), and editing the content of the field. To hide a field, disable it by navigating to the appropriate page on the WordPress admin panel, scrolling until you see the custom field, and unchecking `enable`. To save any changes, click "Update" on the top right.

## List of Custom Fields

### Carousel
* Pages used: Home
* Description: Unlimited autorotating carousel
* Template: `template-parts/carousel.php`
* CSS: N/A
* Fields:

### Paragraph
* Pages used: Home, About
* Description: Paragraph title and content
* Template: `template-parts/paragraph.php`
* CSS: N/A
* Fields:
  * Enable Paragraph Content (True/False)
    * id: enable_paragraph_cf
  * Paragraph Title (Text) **Required**
    * id: paragraph_title
  * Paragraph Content (Wysiwyg Editor)
    * id: paragraph_content

### PIE Helps Section
* Pages used: Home
* Description: Section with three icons and accompanying titles and text
* Template: `template-parts/help-section.php`
* CSS: N/A
* Fields:

Three icon section on the Home page. The section template is under template-parts/help-section.php. The corresponding css is in startertheme.css.  

There are 11 fields:
* Enable Help Section Content (True/False)
  * id: enable_help_section_cf
* Help Section Title (Text)
  * id: help_section_title  

Note that the fields below are combinations of (Image/Title/Text) for (Left/Middle/Right) columns  
* Left Column Image (Image)
  * id: hs_left_column_image
* Left Column Title (Text)
  * id: hs_left_column_title
* Left Column Text (Wysiwyg Editor)
  * id: hs_left_column_text
* Middle Column Image (Image)
  * id: hs_middle_column_image
* Middle Column Title (Text)
  * id: hs_middle_column_title
* Middle Column Text (Wysiwyg Editor)
  * id: hs_middle_column_text
* Right Column Image (Image)
  * id: hs_right_column_image
* Right Column Title (Text)
  * id: hs_right_column_title
* Right Column Text (Wysiwyg Editor)
  * id: hs_right_column_text

### Outreach Section
* Pages used: Home
* Description: Outreach highlights displaying 3 most recent, the rest get archived (hidden unless button is clicked)
* Template: `template-parts/outreach.php`
* CSS: N/A
* Fields:

### Committees
* Pages used: Engagements
* Description: Extra content section
* Template: `template-parts/committees-section.php`
* CSS: N/A
* Fields:

Committees section on the Engagements page. The section template is under template-parts/committees-section.php. No css was used for this.
 
There are three fields:
* Enable Committees Section (True/False)
  * id: enable_committees_section
* Committees Title (Text)
  * id: committees_title
* Committees Paragraph (Wysiwyg Editor)
  * id: committees_paragraph

### Opportunities
* Pages used: Engagements
* Description: Table of upcoming opportunities with a title
* Template: `template-parts/opportunities-section.php`
* CSS: N/A
* Fields:

Opportunities section on the Engagements page. The section template is under template-parts/opportunities-section.php. The corresponding css is in startertheme.css.

There are 7 fields:
* Enable Opportunities Section (True/False)
  * id: enable_opportunities_section
* Opportunities Title (Text)
  * id: opportunities_title
* Column One Title (Text)
  * id: column_one_title
* Column Two Title (Text)
  * id: column_two_title
* Column Three Title (Text)
  * id: column_three_title
* Column Four Title (Text)
  * id: column_four_title
* Opportunity (Repeater)
  * id: opportunity
  * Column 1 (Text Area)
    * id: column_1
  * Column 2 (Text Area)
    * id: column_2
  * Column 3 (Text Area)
    * id: column_3
  * Column 4 (Text Area)
    * id: column_4

### Four icon section
* Pages used: About
* Description: Grid of four icons with accompanying titles and text
* Template: `template-parts/four-icon-section.php`
* CSS: N/A
* Fields:

Four icon section on the About page. The section template is under template-parts/four-icon-section.php. The corresponding css is in startertheme.css.  

There are 13 fields:
* Enable Four Icon Section (True/False)
  * id: enable_four_icon_section_cf 

Note that the fields below are combinations of (Image/Title/Text) for (Top Left/Top Right/Bottom Left/Bottom Right) parts
* Top Left Image (Image)
  * id: fi_top_left_image
* Top Left Title (Text)
  * id: fi_top_left_title
* Top Left Text (Wysiwyg Editor)
  * id: fi_top_left_text
* Top Right Image (Image)
  * id: fi_top_right_image
* Top Right Title (Text)
  * id: fi_top_right_title
* Top Right Text (Wysiwyg Editor)
  * id: fi_top_right_text
* Bottom Left Image (Image)
  * id: fi_bottom_left_image
* Bottom Left Title (Text)
  * id: fi_bottom_left_title
* Bottom Left Text (Wysiwyg Editor)
  * id: fi_bottom_left_text
* Bottom Right Image (Image)
  * id: fi_bottom_right_image
* Bottom Right Title (Text)
  * id: fi_bottom_right_title
* Bottom Right Text (Wysiwyg Editor)
  * id: fi_bottom_right_text

### More About PIE
* Pages used: About
* Description: Alternating text and picture section
* Template: `template-parts/more-about-pie.php`
* CSS: N/A
* Fields:

More about PIE on the About us page. The section template is under template-parts/more-about-pie.php. The corresponding css is in startertheme.css.  

There are 4 fields:
* More about us 1 (Group)
  * id: more_about_us_1
* More about us 2 (Group)
  * id: more_about_us_2
* More about us 3 (Group)
  * id: more_about_us_3
* More about us 4 (Group)
  * id: more_about_us_4

Note that each group contains 3 fields:
* Thumbnail (Image)
  * id: thumbnail
* Title (Text)
  * id: title
* Content (Text Area)
  * id: content

### Member Sign Up
* Pages used: Members
* Description: Member sign up form with title
* Template: `template-parts/member-sign-up.php`
* CSS: N/A
* Fields:

### Board of Directors
* Pages used: Members
* Description: Animated grid of board of directors
* Template: `template-parts/directors.php`
* CSS: N/A
* Fields:

### Organizations
* Pages used: Members
* Description: Table of organizations that PIE works with
* Template: `template-parts/organizations-section.php`
* CSS: N/A
* Fields:

Four icon section on the Members page. The section template is under template-parts/organizations-section.php. The corresponding css is in startertheme.css.

There are 22 fields:
* Enable Organizations Section Content (True/False)
  * id: enable_organizations_section_content_cf 
* Organizations Title (Text)
  * id: os_organizations_title
* Organization Subtitle Left (Text)
  * id: os_organization_subtitle_left
* Organization Subtitle Right (Text)
  * id: os_organization_subtitle_right

Note that the fields below are (Image/Text/Url) for each organization
* Organization Image 1 (Image)
  * id: os_organization_image_1
* Organization Name 1 (Text)
  * id: os_organization_name_1
* Organization Website 1 (Url)
  * id: os_organization_website_1
* Organization Image 2 (Image)
  * id: os_organization_image_2
* Organization Name 2 (Text)
  * id: os_organization_name_2
* Organization Website 2 (Url)
  * id: os_organization_website_2
* Organization Image 3 (Image)
  * id: os_organization_image_3
* Organization Name 3 (Text)
  * id: os_organization_name_3
* Organization Website 3 (Url)
  * id: os_organization_website_3
* Organization Image 4 (Image)
  * id: os_organization_image_4
* Organization Name 4 (Text)
  * id: os_organization_name_4
* Organization Website 4 (Url)
  * id: os_organization_website_4
* Organization Image 5 (Image)
  * id: os_organization_image_5
* Organization Name 5 (Text)
  * id: os_organization_name_5
* Organization Website 5 (Url)
  * id: os_organization_website_5
* Organization Image 6 (Image)
  * id: os_organization_image_6
* Organization Name 6 (Text)
  * id: os_organization_name_6
* Organization Website 6 (Url)
  * id: os_organization_website_6

### Engagement CPT Description
* Pages used: Engagements
* Description: Project/engagement description
* Template: `template-parts/engagements-grid.php`
* CSS: N/A
* Fields:

Project description on the Engagement page. The section template is under content.php. The corresponding css is in startertheme.css.  

There are 2 fields:
* Leading Sentence (Text)
  * id: leading_sentence
* Paragraph (Text area)
  * id: paragraph

### Contact Forms
* Pages used: Contact
* Description: Different contact forms
* Template: `template-parts/contact-forms.php`
* CSS: N/A
* Fields:

### Footer
* Pages used: All pages
* Description: Footer at the bottom of each page
* Template: **TODO**
* CSS: N/A
* Fields: **TODO**

### Theme Settings
* Pages used: Home
* Description: Ticker carousel
* Template: **TODO**
* CSS: N/A
* Fields: **TODO**

### 404 Page
* Pages used: 404
* Description: 404 not found page
* Template: **TODO**
* CSS: N/A
* Fields: **TODO**
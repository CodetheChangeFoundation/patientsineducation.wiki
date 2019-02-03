### Description:
The Member Sign Up form is displayed on the Members page and allows users to sign up and become "Members". To view and export all members: 
1. Navigate to the "Flamingo" tab from the sidebar in the Wordpress admin panel
2. Click on the "Inbound Messages" sub section
3. Select "Member Sign Up" from the channels dropdown and click "Filter"
4. View all members or click "Export" to download an excel file with more information

### For developers:
The template which displays the form is located at `template-parts/member-sign-up.php`. However, the majority of the form is generated with the Custom Form 7 plugin and the Flamingo plugin is used to store the responses into the Wordpress database. To change the form, you will need to change the code from the Contact Form 7 plugin. The current code used to generate the form is:
```html
<div class="">
    <div class="row">
        <div class="col-12 col-md-6 d-flex align-content-between flex-wrap">
            <div class="form-group w-100">[text* member-name class:form-control placeholder "Name"]</div>
            <div class="form-group w-100">[email* email class:form-control placeholder "Email"]</div>
            <div class="form-group w-100">[tel phone-number class:form-control placeholder "Phone"]</div>
        </div>
        <div class="col-12 col-md-6">
            <div class="form-group">[textarea message class:form-control rows:6 placeholder "Message"]</div>
        </div>
        <div class="col-12">
            [submit class:btn class:btn-primary "Submit"]
        </div>
    </div>
</div>
```
To get the form to work with Flamingo, options in the `Additional Settings` tab are required:
```
flamingo_email: "[email]"
flamingo_name: "[member-name]"
flamingo_subject: "[member-name]"
```
In order to get the form to display on the "Members" page:
1. import the `Members Sign Up.json` file into custom fields
2. Go to the Members page and enable the "Member Sign Up Form"
3. Enter the shortcode for the custom form 7. Ex `[contact-form-7 id="299" title="Member Sign Up"]`
LIBRARY DOCUMENTATION

Name – FacebookCustomApi (V 1.0)
Facebook Api Version – 4.14.0
Author – Sagar Kumar Nayak
GitHub link – https://github.com/sagarnayak/FacebookLoginLib
Date – 02/08/2016

Introduction

This library is a replacement for some work done in facebook api for android. If we want to get data do a facebook login and get data from facebook with help of a valid pair of login id and password. User has to write a few lines of code and then he/she can get the required work done easily.

Requirement

min api level – 19 (Android 4.4 Kitkat)
Good Internet Connection
Facebook account & Facebook Application Id

What can we get

Public_Profile(default permission)
id
name
first_name
last_name
age_range
link
gender
locale
picture
timezone
updated_time
verified

user_friends(granted permission without app verification)
user_friends

email(granted permission without app verification)
email

How To Use
Create a facebook account if you don't have one. Then get an application id for your android app from facebook developer site.
Add the library app as a module to your application and add compile statement in gradle. You can also do this with help of adding it as dependencies, as below.

              allprojects {
		            repositories {
			...
			maven { url "https://jitpack.io" }
		        }
	                 }
                             ……….
                               dependencies {
	                           compile 'com.github.sagarnayak:FacebookLoginLib:1.0'
	                }

Add the application id to string.xml in your application and reference it in manifest.xml.

             String.xml
                    <string name="facebook_appid">1768274953453944</string>
      manifest.xml
                                   <application…….
                     <meta-data
                                 android:name="com.facebook.sdk.ApplicationId"
                                 android:value="@string/facebook_appid" />
                      ……….
                      </application>

Add the login button in your application layout as your requirement. Below is the XML for facebook login button.

                               <com.facebook.login.widget.LoginButton
                                      android:id="@+id/login_button"
                                      android:layout_width="wrap_content"
                                      android:layout_height="wrap_content"
                                      android:layout_centerHorizontal="true"
                                      android:layout_centerVertical="true" />

Initialize the Facebook SDK in Java code. Do it before setContentView().

                    FacebookSdk.sdkInitialize(MainActivity.this);

Get a reference to Facebook Login button.
Create object of “FacebookCustomApi” and initialize it with context and reference to the facebook login button.

                              FacebookCustomApi facebookCustomApi;
                              facebookCustomApi = new FacebookCustomApi(MainActivity.this, facebookloginButton);

On your onActivityResult() write this code to trigger the CallBackManager in Library.
                            
                                  @Override
                                   protected void onActivityResult(int requestCode, int resultCode, Intent data) {
                                   super.onActivityResult(requestCode, resultCode, data);
                                  if (requestCode == 64206) { //request code for facebook api
                                           facebookCustomApi.ActivityResult(requestCode, resultCode, data);
                                     }
                                  }

And you are done.
To Get the Values

To get the values from the library use the FacebookCustomApi Object you have created.

Method Signature -
            public ArrayList<HashMap<String, String>> getValues();
Return values -
            ArrayList with length 0 – if the login is not performed yet and no data has been received from facebook server.
            Key value pairs in ArrayList – if successful login is performed and data has been received from facebook server.
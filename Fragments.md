# Fragments.

Let's talk some about [Fragments](http://developer.android.com/guide/components/fragments.html).
First question: What does it for? 
Fragments are used for making better UI on big screens devices. For example, tablets with diagonal more than 7-inches diagonal.

Next question you should ask. Why should i use fragments if i had [Activity class](http://developer.android.com/guide/components/activities.html) already?
The point here is that fragment allows you to change a portion of Activity UI and make that change dynamically.
So you don't have to begin a new activity to show "results" of original activity. You could show information using original activity using part of the Activity UI.
![Fragments](http://developer.android.com/images/fundamentals/fragments.png)

How does it all work?

First of all fragment could not be used without activity. Fragment is embedded in an activity hosting it.
You could think of fragment as a subactivity or mini-activity.

![Fragment Use](https://cloud.githubusercontent.com/assets/15144425/12613529/6a486b52-c50b-11e5-8184-27ba452e436c.png)






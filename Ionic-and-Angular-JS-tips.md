A collection of various things I learned along the way. Of interest to new developers only.

* If you need to display ver large lists, don't be dismayed by browser performance. The fine folks @ ionic have a near native performance solution for that situation - instead of lists, use ionic collections. http://ionicframework.com/docs/api/directive/collectionRepeat/

* You don't need to generate icons for all platforms. Just create a large enough splash and icon png and use <code>ionic resources</code> http://ionicframework.com/docs/cli/icon-splashscreen.html

* Don't load the HTML body till Angular initializes - if you do that, then the screen will jump around after the status bar shows up. To avoid that, don't tag your body with ng-app. Inject it after ionic is ready. For example, this is what I added at the end of my index.html

<pre><code>
<script>
        window.ionic.Platform.ready(function () {
            console.log("******* PLATFORM READY ****");
            angular.bootstrap(document, ['zmApp']);
        });
    </script>
</code></pre>

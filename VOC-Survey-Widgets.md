# VOC Survey Widgets

## Ways to Embed a Survey on a Webpage

There are two mechanisms by which a survey can be installed on a web page: via IFRAME, or via JavaScript widget.

## IFRAME Details

Add this to the page in the location the survey should appear:

```
<iframe src="http://[Public App URL]/surveys/[Survey ID]"></iframe>
```

Replace [Public App URL] with the URL of the Public application.  Replace [Survey ID] with the numeric ID of the survey to display.

Example of running the Public application locally in development mode on port 3000:

```
<iframe src="http://localhost:3000/surveys/4"></iframe>
```

## JavaScript Widget Details

1. Add an empty DIV element to the webpage and define an ID attribute; for example:
```
<div id="survey_target"></div>
```

2. Immediately after the new DIV, add the following for users without JavaScript (the IFRAME version):
```
<noscript>
  <iframe src="http://[Public App URL]/surveys/[Survey ID]"></iframe>
</noscript>
```

3. Add this line to your JavaScript includes, ensuring the target_id parameter matches the DIV ID attribute:
```
<script type="text/javascript"
        src="http://[Public App URL]/widget/widget.js?survey_id=[Survey ID]&target_id=survey_target">
</script>
```

Replace [Public App URL] with the URL of the Public application. Replace [Survey ID] with the numeric ID of the survey to display.
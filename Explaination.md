### HTML Code
```html
<h2><span class="mw-headline" id="Trivia">Trivia</span></h2>

<table class="wikitable" border="1" cellpadding="2" cellspacing="0" 
style="font-size: 90%;">
<tbody><tr align="left">
<th>Ibu negara
</th>
<td><a href="/wiki/Kuala_Lumpur" title="Kuala Lumpur">Kuala Lumpur</a>
</td></tr>
<tr align="left">
<th>Pusat pentadbiran
</th>
```

***

Since there are no unique id for table and there are three table sharing class "wikitable"
There are a traditional method which identify a nearest unique id
```java 
Element element = document.getElementById("Trivia")
```
```html
<span class="mw-headline" id="Trivia">Trivia</span>
```
By calling parent() of the Trivia which is h2 and nextElementSibling() is the Trivia wikitable
## Recap


- Add the forwarding line to controller (find page reference in eXist book)
```
<forward url="{concat($exist:controller, '/views/', 'html-template.xql')}"/>
```
- create a html-template.xql page in the views directory
- add HTML pieces we're using, forgo any CSS for now
- link HTML tutorials worth using (https://www.w3schools.com/html/html_intro.asp and https://www.w3schools.com/html/html_basic.asp) and MDN?
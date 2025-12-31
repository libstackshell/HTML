# HTML
HTML DOM functions using [HtmlAgilityPack](https://html-agility-pack.net/)

```Javascript
function main() {

	var req = http.request();
	req.Method = "GET";
	req.Url = "https://www.orf.at";

	var resp = http.send(req);

	// DOM parsen
    var doc = html.parse(resp.Body);

    // Get elements
    var stories = html.select(doc, ".ticker-story-text");
    var story;
    foreach(story in stories) {
        print("[out id] " + story.Attributes["id"]);
		print("[out text] " + story.InnerText.Trim());
		print("[out html] " + story.InnerHTML);
    }

    // Change elements
    var h1 = html.first(doc, "nav");
    if(h1 != null) {
        html.node_set_text(h1, "Hallo aus ScriptStack!");
        html.node_set_attr(h1, "data-edited", "1");
    }

	// Remove elements
	var banner = html.select(doc, "#sitebar-banner");
	var b;
	foreach(b in banner) {
		html.node_remove(b);
	}

    // Inject HTML
    var body = html.first(doc, "body");
    if(body != null) {
        html.node_append_html(body, "<div id='injected'>Injected!</div>");
    }

    // Resultierendes HTML ausgeben
    var out = html.html(doc);
    print(out);
	
}
```

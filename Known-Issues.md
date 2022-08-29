# Google charts overflowing elements or missing tooltip's wrapper

### Issue:

1. Overflowing elements or missing tooltip wrapper like shown in an image below:

![](https://github.com/IBM/ca_customvis/blob/master/code-samples/11.2.3/googlebar/google-charts-issues-sample.png)

2. Console error saying `Unsafe attempt to load URL about:blank(...) from frame with url (...). Domains, protocols and ports must match.`

### Solution:

Use custom `loadGoogleCharts()` function from [google-vizbundle-util](https://github.com/IBM/ca_customvis/blob/google-customvis-update/code-samples/11.2.3/googlebar/google-vizbundle-utils.tgz), instead of using official google charts loader from "https://www.gstatic.com/charts/loader.js".

**Sample usage:**

```js
import { loadGoogleCharts } from "@vida/google-vizbundle-utils";

const loadPromise = loadGoogleCharts();

// After loadPromise resolvers, use Google Charts API.
loadPromise.then( () => google.charts.load( "current", { packages: [ "corechart" ] } ) );
loadPromise.then( () => google.charts.setOnLoadCallback( () => this._chart = new google.visualization.BarChart( _node ) ) );
```

Check out full example on [Google Bar sample](https://github.com/IBM/ca_customvis/tree/master/code-samples/11.2.3/googlebar)
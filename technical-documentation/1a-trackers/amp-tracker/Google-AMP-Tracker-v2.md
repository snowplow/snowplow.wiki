<a name="top" />

[**HOME**](Home) » [**SNOWPLOW TECHNICAL DOCUMENTATION**](Snowplow-technical-documentation) » [**Trackers**](trackers) » Google AMP Tracker v2

## Contents

- 1 [Overview](#overview)
  - 1.1 [Redshift users](#redshiftUsers)
- 2 [Standard variables](#vars)
  - 2.1 [collectorHost](#collectorHost)
  - 2.2 [appId](#appId)
  - 2.2 [userId](#userid)
  - 2.3 [customContexts](#customContexts)
- 3 [Tracking events](#events)
  - 3.1 [Page view](#pageView)
  - 3.2 [Structured event](#structEvent)
  - 3.3 [Page pings](#pagePings)
  - 3.4 [Custom events](#customEvents)
- 4 [Analytics](#analytics)
  - 4.1 [Standard fields](#standardFields)
  - 4.2 [Page view and ping aggregation](#ppAggregation)
  - 4.3 [User Identification](#userIdentification)
    - 4.3.1 [JS-tracker page to AMP page](#jsToAmp)
    - 4.3.2 [AMP page to JS-tracker page](#AmpToJs)
- 5. [Reporting Issues and Contributing](#IssuesAndContributing)

<a name="overview" />

## 1. Overview

Snowplow is collaborating with Google on their [Accelerated Mobile Pages Project][amp] (AMPP or AMP for short). AMP is an open source (Apache License 2.0) initiative to improve the mobile web experience by optimizing web pages for mobile devices.

To learn more about analytics for AMP pages see the [amp-analytics][amp-analytics] reference. For general information about AMP see [What Is AMP?][amp-what] on the [Accelerated Mobile Pages (AMP) Project][amp] site.

Snowplow is natively integrated into the project, so pages optimized with AMP HTML can be tracked in Snowplow by adding the appropriate `amp-analytics` tag to your pages:

```html
<body>
  ...
  <amp-analytics type="snowplow_v2" id="snowplow_v2">
  <script type="application/json">
  {
    ...
  }
  </script>
  </amp-analytics>
</body>
```

[Back to top](#top)

<a name="redshiftUsers">

### 1.1 Redshift Users

The v2 AMP tracker attaches two custom contexts to all events by defaul. Redshift users using RDB 0.16 or earlier must create the `amp_id_1` and `amp_web_page_1` tables before use. [SQL definitions can be found in Iglu central][Iglu-central-sql]

[Back to top](#top)

<a name="vars" />

## 2. Standard variables

`collectorHost` and `appId` must be provided in the `"vars"` section of the tag:

```javascript
"vars": {
  ...
},
```

The rest are optional

[Back to top](#top)

<a name="collectorHost" />

### 2.1 `collectorHost`

Specify the host to your collector like so:

```javascript
"vars": {
  "collectorHost": "snowplow-collector.acme.com",
  ...
```

Notes:

* Do *not* include the protocol aka schema (`http(s)://`)
* Do *not* include a trailing slash
* Use of HTTPS is mandatory in AMP, so your Snowplow collector **must** support HTTPS

[Back to top](#top)

<a name="appId" />

### 2.2 `appId`

You must set the application ID for the website you are tracking via AMP:

```javascript
"vars": {
  "appId": "campaign-microsite",
  ...
```

Notes:

* You do not have to use the `appId` to distinguish AMP traffic from other web traffic (unless you want to) - see the [Analytics](#analytics) section for an alternative approach

[Back to top](#top)

<a name="userid" />

### 2.3 `userId`

Specify the optional `"userId"` var to set the uid/user_id [Snowplow tracker protocol][tracker-protocol] field.

```javascript
"vars": {
  "userId": "someUserId",
  ...
```

[Back to top](#top)

<a name="customContexts" />

### 2.4 `customContexts`

Custom contexts may be added by including Self-Describing JSON as a `"customContexts"` var, with `"` characters escaped:

```javascript
"vars": {
  "customContexts":  "{\"schema\":\"iglu:com.acme/first_context/jsonschema/1-0-0\",\"data\":{\"someKey\":\"someValue\"}}"
  ...
```

Multiple custom contexts may be added by separating each self-describing JSON with a comma:

```javascript
"vars": {
  "customContexts":  "{\"schema\":\"iglu:com.acme/first_context/jsonschema/1-0-0\",\"data\":{\"someKey\":\"someValue\"}},{\"schema\":\"iglu:com.acme/second_context/jsonschema/1-0-0\",\"data\":{\"someOtherKey\":\"someOtherValue\"}}"
  ...
```

Custom contexts may either be set globally for all events (as a top-level var, see above) or per-event trigger:

```javascript
...
"triggers": {
...
  "defaultPageview": {
    "on": "click",
    "selector": "visible",
    "request": "pageView",
    "vars": {
      "customContexts":  "{\"schema\":\"iglu:com.acme/first_context/jsonschema/1-0-0\",\"data\":{\"someKey\":\"someValue\"}}"
    }
  }
}
...
```

These approaches may not currently be mixed, however.

[Back to top](#top)

<a name="events">

## 3. Tracking events

The following trigger request values are supported for the Snowplow Analytics configuration:

 * `pageView` for page view tracking
 * `structEvent` for structured event tracking
 * `pagePing` for page ping tracking
 * `selfDescribingEvent` for custom event tracking


All event tracking is disabled by default; you can enable it on an event-by-event basis as follows:

[Back to top](#top)

<a name="pageView" />

### 3.1 Page view

Enable the page view tracking like so:

```html
<amp-analytics type="snowplow_v2" id="event1">
<script type="application/json">
{
  "vars": {
    "collectorHost": "snowplow-collector.acme.com",  // Replace with your collector host
    "appId": "campaign-microsite"                    // Replace with your app ID
  },
  "triggers": {
    "trackPageview": {  // Trigger names can be any string. trackPageview is not a required name
      "on": "visible",
      "request": "pageView"
    }
  }
}
</script>
</amp-analytics>
```

[Back to top](#top)

<a name="structEvent" />

### 3.2 Structured events

Structured events are user interactions with content that can be tracked independently from a web page or a screen load. "Structured" refers to the Google Analytics-style structure of having up to five fields (with only the first two required).

Events can be sent by setting the AMP trigger request value to event and setting the required event category and action fields.

The following example uses the selector attribute of the trigger to send an event when a particular element is clicked:

```html
<amp-analytics type="snowplow_v2" id="event2">
<script type="application/json">
{
  "vars": {
    "collectorHost": "snowplow-collector.acme.com",  // Replace with your collector host
    "appId": "campaign-microsite"                    // Replace with your app ID
  },
  "triggers": {
    "trackClickOnHeader" : {
      "on": "click",
      "selector": "#header",
      "request": "structEvent",
      "vars": {
        "structEventCategory": "ui-components",
        "structEventAction": "header-click"
      }
    }
  }
}
</script>
</amp-analytics>
```

You can set key-value pairs for the following event fields in the vars attribute of the trigger:

| **Argument**          | **Description**                                                  | **Required?** | **Validation**           |
|----------------------:|:-----------------------------------------------------------------|:--------------|:-------------------------|
| `structEventCategory` | The grouping of structured events which this `action` belongs to | Yes           | String                   |
| `structEventAction`   | Defines the type of user interaction which this event involves   | Yes           | String                   |
| `structEventLabel`    | A string to provide additional dimensions to the event data      | No            | String                   |
| `structEventProperty` | A string describing the object or the action performed on it     | No            | String                   |
| `structEventValue`    | A value to provide numerical data about the event                | No            | Int or Float             |

[Back to top](#top)

<a name="pagePings" />

### 3.3 Page pings

Enable the page view tracking like so:

```html
<amp-analytics type="snowplow_v2" id="event3">
<script type="application/json">
{
  "vars": {
    "collectorHost": "snowplow-collector.acme.com",  // Replace with your collector host
    "appId": "campaign-microsite"                    // Replace with your app ID
  },
  "triggers": {
    "trackPagePings": {
      "on": "timer",
      "request": "pagePing",
      "timerSpec": {
        "interval": 30,      // Set to desired ping interval
        "maxTimerLength": 1800,
        "immediate": false,
        "startSpec": {
          "on": "visible",
          "selector": ":root"
        },
        "stopSpec": {
          "on": "hidden",
          "selector": ":root"
        }
      }
    }
  }
}
</script>
</amp-analytics>
```

All events are sent with an [AMP web page][amp-wp-schema] context, for aggregation of pings by page view id.

[Back to top](#top)

<a name="customEvents">

### 3.4 Custom events

Custom events may be sent via the AMP tracker by passing the schema vendor, and version, and an escaped JSON of the desired data, as follows:


```html
<amp-analytics type="snowplow_v2" id="event3">
<script type="application/json">
{
  "vars": {
    "collectorHost": "snowplow-collector.acme.com",  // Replace with your collector host
    "appId": "campaign-microsite"                    // Replace with your app ID
  },
  "triggers": {
    "trackSelfDescribingEvent": {
      "on": "click",
      "selector": "a",
      "request": "selfDescribingEvent",
      "vars": {
        "customEventSchemaVendor": "com.snowplowanalytics.snowplow",
        "customEventSchemaName": "link_click",
        "customEventSchemaVersion": "1-0-1",
        "customEventSchemaData": "{\"targetUrl\":\"${targetUrl}\",\"elementId\":\"TEST\",\"elementContent\":\"${elementContent}\"}"
      }
    }
  }
}
</script>
</amp-analytics>
```

[Back to top](#top)

<a name="analytics">

## 4. Analytics

v2 of the tracker brings with it significant improvements in our ability to model and gain insights.

[Back to top](#top)

<a name="standardFields">

### 4.1 Standard fields

All events sent via this tracker will have:

* `v_tracker` set to `amp-1.0.0`
* `platform` set to `web`

If you want to analyze events sent via this tracker, you may prefer to query for `v_tracker LIKE 'amp-%'` to future-proof your query against future releases of this tracker (which may change the version number).

[Back to top](#top)

<a name="ppAggregation">

### 4.2 Page view and ping aggregation

By default, the [AMP web page context][amp-wp-schema] is attached to every event. This will contain the AMP-defined [PAGE_VIEW_ID_64][pvid-definition], which is a unique page view ID, similar to the Snowplow page view ID.

Users can aggregate page views, page pings and other events on-page by this ID to aggregate engaged time, and model events to a page view level.

Note that page pings and the page view ID itself are not defined by Snowplow's logic, but by what's made available by AMP - therefore applying the same logic to this data as that produced by the Javascript tracker is liable to produce different results.

[Back to top](#top)

<a name="userIdentification">

### 4.3 User Identification

By default, the [AMP ID][amp-id-schema] context is attached to every event. This contains the [AMP Client ID][amp-client-id], the `user_id` (if set via the `userId` var), and the domain_userid (if passed to an AMP page via cross-domain linking - more detail below).

This provides a map between the main relevant identifiers, which can be used to model user journeys across platforms. Users can choose to instrument further user identification methods using custom contexts.

The tracker is designed to handle user journeys as follows:

[Back to top](#top)

<a name="jsToAmp">

#### 4.3.1 JS-tracker page to AMP page

Where a user moves from a standard web page, tracked by the Javascript tracker, to an AMP page, the domain userid from the Javascript tracker can be passed to the AMP tracker by enabling the [Javascript tracker's crossDomainLinker][x-domain-link]. The AMP tracker will parse the value from the querystring, and attach it to all events, along with the AMP client ID, via the AMP ID context.

The AMP tracker uses a combination of cookies and the AMP linker to attempt to retain the value, however due to the nature of AMP pages, there is no guarantee that the value will be retained across sessions. To ensure best possible retention of the value within the session, make sure the tracker config has linker pages enabled for your AMP domains:

```
...
"linkers": {
  "enabled": true,
  "proxyOnly": false,
  "destinationDomains": ["ampdomain"]
},
...
```

Data models should be designed for an 'at least once' identification structure - in other words, configuring the cross-domain linker correcttly will ensure at least one event contains both AMP ID and domain User ID. Models should aim to map this across all events. Of course, this method of identification depends on the user traveling directly from a JS-tracked page to an AMP page at least once.

[Back to top](#top)


<a name="AmpToJs">

#### 4.3.2 AMP page to JS-tracker page

Where a user moves frrom an AMP page to a standard web page which is tracked by the Javascript tracker, the AMP tracker will use AMP's linker functionality to append the AMP CLient ID to the querystring, as long as linkers are enabled for the destination domain:

```
...
"linkers": {
  "enabled": true,
  "proxyOnly": false,
  "destinationDomains": ["destDomain"]
},
...
```

This will add a querystring parameter 'linker=' to the destination url, which contains the amp_id value, base-64 encoded. This will look something like this: `?linker=1*1c1wx43*amp_id*amp-a1b23cDEfGhIjkl4mnoPqr.`

The structure of this param is explained in [the AMP documentation][amp-linker-docs] - models can extract the base64-encoded AMP Client ID, decode it, and map it to the domain userid (or any other user value) from the Javascript tracker.

[Back to top](#top)

<a name="IssuesAndContributing">

## 5. Reporting Issues and Contributing

A fork of the AMP project can be found in the [Snowplow Incubator][sp-incubator] Github Repo. Please submit issues, bugreports and PRs to this repo.

[Back to top](#top)

[amp]: https://www.ampproject.org/
[amp-what]: https://www.ampproject.org/docs/get_started/about-amp.html
[amp-analytics]: https://www.ampproject.org/docs/reference/extended/amp-analytics.html
[Iglu-central-sql]: https://github.com/snowplow/iglu-central/tree/master/sql/dev.amp.snowplow
[tracker-protocol]: https://github.com/snowplow/snowplow/wiki/snowplow-tracker-protocol
[amp-wp-schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/dev.amp.snowplow/amp_web_page/jsonschema/1-0-0
[pvid-definition]: https://github.com/ampproject/amphtml/blob/master/spec/amp-var-substitutions.md#page-view-id-64
[amp-id-schema]: https://github.com/snowplow/iglu-central/blob/master/schemas/dev.amp.snowplow/amp_id/jsonschema/1-0-0
[amp-client-id]: https://github.com/ampproject/amphtml/blob/master/spec/amp-var-substitutions.md#client-id
[x-domain-link]: https://github.com/snowplow/snowplow/wiki/1-General-parameters-for-the-Javascript-tracker#2217-configuring-cross-domain-tracking
[amp-linker-docs]: https://github.com/ampproject/amphtml/blob/master/extensions/amp-analytics/linker-id-receiving.md
[sp-incubator]: https://github.com/snowplow-incubator/amphtml

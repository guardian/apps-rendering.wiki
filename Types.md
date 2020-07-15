# @guardian/types

We can see a variety of Types used in Apps-Rendering - [here](https://github.com/guardian/apps-rendering/blob/master/src/format.ts)

One version:
Types of Articles: 
In order to apply the appropriate format/styling for specific articles we first need to look `format.ts`
Each article is a `**type**`. 
```
const enum Design {
    Article,
    Media,
    Review,
    Analysis,
    Comment,
    Feature,
    Live,
    Recipe,
    MatchReport,
    Interview,
    GuardianView,
    Quiz,
    AdvertisementFeature,
    Interactive
}
```
How is a 'type' detected?
1. A rendering request arrives to apps-rendering, within `item.ts` 


```
else if (isComment(tags)) {
        const item = itemFieldsWithBody(context, request);
        return {
            design: Design.Comment,
            ...item,
            pillar: item.pillar === Pillar.News ? Pillar.Opinion : item.pillar
        };
```

```
const isComment =
    hasSomeTag(['tone/comment', 'tone/letters']);
```

# @guardian/types

Dealing with all the ways an article can look... but how?

Each articlke is a type, we have `live`, `media`, `analysis`, `comment` and more.

Types are defined and quantified centrally to be used consistently across apps and dot-com rendering [https://github.com/guardian/types](https://github.com/guardian/types)

This sets out the type definitions which allows us to refer to specific types of articles in our code base.

We can see a variety of Types used in Apps-Rendering - [here](https://github.com/guardian/apps-rendering/blob/master/src/format.ts)

## Types Defined:
Types of Articles: 
In order to apply the appropriate format/styling for specific articles we first need to look `format.ts` [here](https://github.com/guardian/types/blob/master/Format.ts)

Each article is a `**type**`. 

Defined in CAPI-Live as: `"id": "type/article",`
```
// ----- Types ----- //

const enum Pillar {
    News,
    Opinion,
    Sport,
    Culture,
    Lifestyle,
}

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

const enum Display {
    Standard,
    Immersive,
    Showcase,
    NumberedList,
    Column
}

interface Format {
    pillar: Pillar;
    design: Design;
    display: Display;
}


// ----- Exports ----- //

export {
    Pillar,
    Design,
    Display,
    Format,
}
```

Here Enums are used [more here](https://www.typescriptlang.org/docs/handbook/enums.html)
### Creating a create a set of distinct cases

# How is a 'type' detected?
### 1. A rendering request arrives to apps-rendering, within `item.ts` 

- CAPI data is parsed in:
```
const fromCapi = (context: Context) => (request: RenderingRequest): Item => {
```
- checking CAPI data for appropriate tag id:
The hasSomeTag() function looks at the tags ID within CAPI for the and returns a Boolean value if present
```
const hasSomeTag = (tagIds: string[]) => (tags: Tag[]): boolean =>
    tags.some(tag => tagIds.includes(tag.id));
```
- An example of an Opinion article:
A Boolean value is generated through the hasSomeTag() 
```
const isComment =
    hasSomeTag(['tone/comment', 'tone/letters']);
```
- In this case the if isComment returns True:
```
else if (isComment(tags)) {
        const item = itemFieldsWithBody(context, request);
        return {
            design: Design.Comment,
            ...item,
            pillar: item.pillar === Pillar.News ? Pillar.Opinion : item.pillar
```
We can see design set to `design: Design.Comment` 


### 2. Now we categorised the article as a `type` we are able to apply designs to it

- Within `img.ts` we can apply specific styling for that particular type of article.
This means different types of articles can have specific design parameters for each.

for example:
```
const styles = (role: Option<Role>, format?: Format): SerializedStyles => {
    const backgroundColour = () => {
    switch (format?.design) {
        case Design.Media:
            return neutral[20];
        case Design.Comment:
            return neutral[86];
        default:
            return neutral[97];
    }
    };
    // const backgroundColour = format?.design === Design.Media ? neutral[20] : neutral[97];
    return pipe2(
        role,
        map(imageRole => imageRole),
        withDefault(Role.HalfWidth),
    ) === Role.Thumbnail ? css`color: ${neutral[60]};`
        : css`
            background-color: ${backgroundColour()};
            ${darkModeCss`background-color: ${neutral[20]};`}
            color: ${neutral[60]};
        `;
}
```



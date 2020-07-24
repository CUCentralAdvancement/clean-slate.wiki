While looking at the react-select project, I noticed the maintainer did work for Atlassian creating their design system. Upon looking at the design system he helped create, I noticed that it was well documented and had good advice on how they thought you should plan to add components to the system.

https://atlaskit.atlassian.com/docs/guides/component-design

There are other sections with good bits of information, and I also think that there are other React-based design systems I could gather insight from.

The purpose of this issue is to collect thoughts on extending and maintaining design systems and turn those thoughts into MDX docs in Storybook. I created some MDX docs as stubs, but they aren't really in the fashion of "guides".
For "how to use colors", I like how they created https://atlassian.design/guidelines/brand/color and explained the use of primary, secondary, and extended palettes. They don't have any design token names like primary-light-a but they do explain more of how to use the colors in https://atlassian.design/guidelines/product/foundations/color.

The grid documentation https://atlassian.design/guidelines/product/foundations/grid reminds me of the spaces: [0,4,8,16,32,64] constraint-based theme variable. They have a progression of 4, 8, 16 pixel relationships in their baseline grid example, and if you use constraints like the spaces theme variable, then the rest of the design will remain proportional rather than whatever number of pixels some developer thought looked good one day.

And since I like to talk about buttons: https://atlaskit.atlassian.com/packages/core/button. Maybe checking base components for what props other people put on them would also be a good idea.

Resources:
- An unfinished design system, but ideas from creating and maintaining others: https://github.com/Thinkmill/design-system
- Atlassian guides: https://atlaskit.atlassian.com/docs/guides/component-design
- Atlassian branding: https://atlassian.design/guidelines/brand/color
- Atlassian components: https://atlaskit.atlassian.com/packages/core/button
- Chakra UI based on styled-system: https://chakra-ui.com/principles
- Elastic Search UI - https://github.com/elastic/eui
- Emulsify demo - https://www.emulsify.info/demo/
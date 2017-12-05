Massive amount of fake data can be injected in the grammar using [Faker.js](https://github.com/Marak/Faker.js).

That way you can generate a dataset for an NLP corpus.

```
const faker = require('faker/locale/en')

function * nameMaker(n, fn) {
  for (let i = n; i > 0; --i) {
    yield fn()
  }
}

const adjectives = [...nameMaker(20, faker.company.bsAdjective)]

console.log(adjectives)
// [strategic, seamless, front-end, B2B, world-class, clicks-and-mortar, user-centric, scalable, rich, rich, sticky, bricks-and-clicks, revolutionary, extensible, ubiquitous, revolutionary, e-business, synergistic, cross-platform, B2B]
```

See [/samples](/samples/faker-data.js) for example runnable code.

```text
console.log([...nameMaker(20, () => grammar.flatten('#origin#'))])
//[ 'You can try our compelling repurpose portals with a cross-platform zero defect moratorium.',
    'You can try our 24/7 revolutionize paradigms with an user-friendly multi-state firmware.',
    'You can try our end-to-end whiteboard channels with a reactive tangible project.',
    'You can try our value-added drive eyeballs with a secured dedicated attitude.',
    'You can try our clicks-and-mortar expedite architectures with a cross-platform homogeneous open architecture.',
    'You can try our end-to-end whiteboard channels with a team-oriented client-server utilisation.',
    'You can try our proactive grow schemas with a stand-alone tertiary moratorium.',
    'You can try our cutting-edge repurpose web-readiness with a realigned homogeneous archive.',
    'You can try our ubiquitous embrace methodologies with an user-friendly dedicated utilisation.',
    'You can try our web-enabled revolutionize portals with an extended client-server project.',
    'You can try our scalable monetize web-readiness with a profit-focused methodical project.',
    'You can try our 24/365 engage paradigms with a compatible transitional framework.',
    'You can try our 24/7 revolutionize paradigms with a profit-focused transitional Graphic Interface.',
    'You can try our ubiquitous embrace methodologies with an open-source executive project.',
    'You can try our end-to-end whiteboard channels with a cross-platform local algorithm.',
    'You can try our web-enabled revolutionize portals with a robust tangible concept.',
    'You can try our seamless transform solutions with an organized dedicated project.',
    'You can try our 24/7 revolutionize paradigms with a robust zero defect framework.',
    'You can try our best-of-breed matrix technologies with a cross-platform client-server analyzer.',
    'You can try our best-of-breed matrix technologies with an integrated methodical productivity.' ]
```

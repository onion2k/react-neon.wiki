Install the module using `npm i react-neon` first, then import it in to your React app using `import withNeon from 'react-neon';` in your code. If you're using one of the included effects you'll also need to import the fx library using `import withNeon, { fx } from 'react-neon';`.

`withNeon` is a React HoC, so you can use it when you export your component class and define an effect at the same time.

`export class withNeon(myComponent, new fx.Particles());`


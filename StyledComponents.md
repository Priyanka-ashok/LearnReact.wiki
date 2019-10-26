## INSTALLATION : 
Installing styled components -- ``npm install --save styled-components``

## GETING STARTED 👍 
   Its a way of enhancing the CSS for styling the react Components.
   Automatic Critical CSS 
   It keeps a track on which components are rendered on the page and injects the styles 

1) Styled-components use tagged template literals to style your components.

2) Tile Components renders the 'h1' tag with styles
   const Title = styled.h1`
    font-size: 1.5em;
  `;

3) Based on Props: 
   You can style the components based on its Props
   
   ```color : ${props=>props.select ? "pink" : "red"}
   <Button select>ClickME</Button>
   
   ===> select is the prop passed to the components; which selects the color based on conditional rendering

4) Extending Styles using` Styled()` constructor
   ```
   ==> When u need to inherit the styles from another component it can be done using styled() color is common to 
    both the components

   const override = styled.div`color:red`;

   const button1 = styled(override)``;

   const button2 = styled(override)``;

5) Passed Props : 

6) PseudoElements, PseudoSelectors, and Nesting : 
   ```
   PseudoElements and selectors are directly attached to the component 
   :: before, :hover
   &:before
   & ~ &
   & + & 
   If you put selectors in without the ampersand, they will refer to children of the component.
   So, ampersand can be used to increase the specificity of rules on the component
   
7) Attaching additional props: 
   ```
   1) To avoid extra wrapper pass a prop to the rendered component
   2) attrs constructor (attribute) to attach additional attribute to component
   3) Can attach `static-props` and `dynamic-props` to the component
   
   
   Const Input = styled.input.attrs (props =>({

   // define the static props
   type= "password"

   // define the dynamic props
   size : props.size || "2rem")}) `color: red;

   // Using the dynamically computed prop using a template literals
   margin:${props=>props.size}`;

   <Input placeholder="Type your password">

   <Input placeholder="Enter the message" size="1rem">
 
8) Animations : 

  ```
  CSS animations with @keyframes aren't scoped to a single component but you still don't want them to be global to 
  avoid name collisions.
  Export a keyframe which will generate a unique instance which can be used throughout.

  const rotate = keyframes` 
  from {
  transform: rotate(0deg);
  }
  to {
  transform: rotate(0deg);
  }
  const Rotate = styled.div`
  animation: ${rotate} 2s linear ease-in;
  `;
  <Rotate></Rotate>
  Make sure all style fragments are using CSS helper 

  const styles = css `
  animation: ${rotate} 2s linear ease-in;
  `

9) Helper : createGlobalStyle, CSS: 
   ```
   createGlobalStyle:
   A helper function to generate a special StyledComponent that handles global styles
   In the case of createGlobalStyle, this limitation of being scoped to the local class is removed and things like 
   CSS resets or base stylesheets can be applied

    import {createGlobalStyle } from styled-components
    const GlobalStyle = createGlobalStyle`
    body {
    box-sizing: "border-box";
    }
     `
   CSS:
   A helper function to generate CSS from a template literals with interpolations
   Can be used when u need to insert a template literals(${}) or function interpolations
   import {css} from styled-components
   const size = styled.div`
   margin : ${props=>props.select && css `margin:20px`};
  `;
   
   KEYFRAMES:
   A helper method to create keyframes for animations
   import {keyframes} from syled-components;

   const fadeIn = keyframes`
    0% {
    opacity: 0;
    }
   100% {
    opacity: 1;
    }
   `
  const FadeInButton = styled.button`
  animation: 1s ${fadeIn} ease-out;
  `
  If you are composing style rule as a partial, make sure to use the `css` helper



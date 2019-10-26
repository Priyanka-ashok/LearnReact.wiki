## INSTALLATION : 
Installing styled components -- > ``npm install --save styled-components``

## GETING STARTED :
1) Styled-components use tagged template literals to style your components.

2) Tile Components renders the 'h1' tag with styles
   >  const Title = styled.h1``
>     `font-size: 1.5em;`
>   ``;

3) Based on Props: 
   You can style the components based on its Props
   
   color : ${props=>props.select ? "pink" : "red"}
   <Button select>ClickME</Button>
   
   ===> select is the prop passed to the components; which selects the color based on conditional rendering
   

---------------------------------------------------------------------------------------------------
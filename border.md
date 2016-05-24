## border
````
<style>
div.box { width:100px; height:100px; 
border-left:1px green solid; 
border-right:1px blue solid;
border-top:1px red solid;
border-bottom:1px grey solid; }
</style>
````
* border-left 왼쪽 선
* border-right 오른쪽 선
* border-top 윗쪽 선
* border-bottom 선

````
div.box_1 { 
width:100px; 
height:100px; 
border-width:1px 2px 3px 4px; 
border-color:red green blue grey; 
border-style:solid dotted dashed double;
border-radius:50%;
/* border-readius는 호환성이 떨어져 익스9인부터는 노출이 안됨 */}
````
* border-width: 선 굵기 1px 2px 3px 4px= 1~4번 시계방향으로 적용
* border-color: red green blue grey = red~grey 시계방향으로 적용
* border-style: solid dotted dashed double = solid ~ double 시계방향으로 적용
* border-readius: 10px 20px 30px 40px 둥근 사각형을만들며 시계방향으로 적용되며 50%로 값을주면 둥근 사각형이 된다.

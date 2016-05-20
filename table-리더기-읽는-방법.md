````
scope="row" 왼쪽에서 오른쪽을 읽음
<tr>
  <th scope="row">test</th>
  <th>test</th>
  <th>test</th>
  <th>test</th>
</tr>

scope="rowgroub" 병합된 아이들을 인식함 row로하면 첫뻔재만 읽고 안읽어줌
<thead>
  <tr>
    <th colspan="4" scope="rowgroub">test</th>
  </tr>
  <tr>
    <th>test</th>
    <th>test</th>
    <th>test</th>
  </tr>
</thead>
<tbody>
  <tr>
    <th>test</th>
    <td>test</td>
    <td>test</td>
    <td>test</td>
  </tr>
</tobdy>

scope="col" 위에서 아래로 읽음
<tbody>
  <tr>
    <td scope="col">test</td>
    <td>test</td>
    <td>test</td>
    <td>test</td>
  </tr>
</tobdy>
````
People often make a menu (for website OR for sofware) , and often they (not everyone) make it static, as like (main menu item, sub menu, sub - sub menu)

maximum three level menu.

and they write down the code as a HARD code.


SO, i am here to teach you how can you make your menu multi leveled, as i said,

you can make your menu as "main menu item -> sub- menu item -> sub-sub menu item -> sub-sub-sub menu item....... and

unlimited sub items.... no bound."


first of all,

you have to make a table, with rows ->

id (int PK), menu_item_name (varchar), root (int)

thats it,

now, give the root column a default value (0),

the purpose is -- ( if you give no root to an entry, it will take 0 as default )

and we take that item as our MAIN MENU ITEM,

now, insert some data like below,


<table>
    <thead>
<tr class="titleTr">
            <th>id</th>
            <th>menu_item_name</th>
            <th>root</th>
        </tr>
</thead>
    <tbody>
<tr class="odd">
            <td>1</td>
            <td>Home</td>
            <td>0</td>
        </tr>
<tr class="even">
            <td>2</td>
            <td>About Us</td>
            <td>0</td>
        </tr>
<tr class="odd">
            <td>3</td>
            <td>Contact Us</td>
            <td>0</td>
        </tr>
<tr class="even">
            <td>4</td>
            <td>Portfolio</td>
            <td>0</td>
        </tr>
<tr class="odd">
            <td>5</td>
            <td>Security Product</td>
            <td>4</td>
        </tr>
<tr class="even">
            <td>6</td>
            <td>Safety Product</td>
            <td>4</td>
        </tr>
<tr class="odd">
            <td>7</td>
            <td>Comfort Product</td>
            <td>4</td>
        </tr>
<tr class="even">
            <td>8</td>
            <td>Security Product 1</td>
            <td>5</td>
        </tr>
<tr class="odd">
            <td>9</td>
            <td>Security Product 2</td>
            <td>5</td>
        </tr>
<tr class="even">
            <td>10</td>
            <td>Safety Product 1</td>
            <td>6</td>
        </tr>
<tr class="odd">
            <td>11</td>
            <td>Safety Product 2</td>
            <td>6</td>
        </tr>
<tr class="even">
            <td>12</td>
            <td>Comfort Product1</td>
            <td>7</td>
        </tr>
<tr class="odd">
            <td>13</td>
            <td>Comfort Product2</td>
            <td>7</td>
        </tr>
<tr class="even">
            <td>14</td>
            <td>Security Product1's Sub Product1</td>
            <td>8</td>
        </tr>
<tr class="odd">
            <td>15</td>
            <td>Security Product1's Sub Product2</td>
            <td>8</td>
        </tr>
</tbody>
</table>
<style>
    table, table tr, table tr td, table tr th {
    border: 1px solid #cbcbcb;
    border-collapse: collapse;
    padding: 9px;
}
table {
    float: left;
    width: 660px;
}
    table tr td{
       color : green;
    }
    table tr.titleTr{
        background-color: gray;
    }
    table tr.titleTr th{
       text-shadow: 0px 0px 1px #000000;
    }
    table tr.odd{
        background-color: #FFFFFF;
    }
    table tr.even{
        background-color: #e8edff;
    }
</style>`

etc........................


And now, we have to run the query to fetch items from the table,


1. first of all, fetch all items who has the root = 0  (main items)



2. then, you have to pass these above item's ids to a recursive function,


query_for_main_items: >>
`
<?php
$data=fetch_items_with_id_where_root=0
        echo "<ul>";
        foreach($data as $d):
              echo "<li>".$d->menu_item_name."</li>";
              fetchAllItemsOfThisRoot($d->id); // recursive function calling.. for first time.
        endforeach;
        echo "</ul>";
?>
`
        
query_for_sub_menu_items: >> 
`
<?php
fetchAllItemsOfThisRoot($root_id){
              $data=fetch_items_with_id_where_root=$root_id
              echo "<ul>";
              foreach($data as $d):
                     echo "<li>".$d->menu_item_name."</li>";
                     fetchAllItemsOfThisRoot($d->id); // recursive function calling..
              endforeach;
             echo "</ul>";
        }
?>
`
        
thats it,

if i get the feedback, i will proceed to the next level, where you will give the address
link to each of the items generated above, dynamically.
`

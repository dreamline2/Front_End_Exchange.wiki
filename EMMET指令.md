因為時常忘記 來做這邊做個紀錄 
20131204

# HTML快捷指令

### Child: >

* **nav>ul>li**

`<nav>
    <ul>
        <li></li>
    </ul>
</nav>`


### Sibling: +

* **div+p+bq**

`<div></div>`
`<p></p>`
`<blockquote></blockquote>`

### Climb-up: ^
* **div+div>p>span+em^bq**

` <div></div>`
` <div>
     `<p><span></span><em></em></p>`
     `<blockquote></blockquote>`
 </div> `
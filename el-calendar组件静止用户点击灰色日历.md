```css
// 静止用户点击上一个月灰色部分日期
 /deep/ .el-calendar-table:not(.is-range) td.prev {
   pointer-events: none;
 }

 // 静止用户点击下一个月灰色部分日期
 /deep/ .el-calendar-table:not(.is-range) td.next {
   pointer-events: none;
 }
```
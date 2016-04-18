1. 数字取整
```html
<fmt:formatNumber type="number" value="${totalCount / pageSize}" maxFractionDigits="0"/>
```

1. 时间格式化
```html
<fmt:formatDate pattern="yyyy-MM-dd HH:mm" value="${time}" type="both" />
```
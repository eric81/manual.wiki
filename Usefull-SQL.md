* 按天统计

```
SELECT
	count(id),
	DAY (create_time)
FROM
	info
WHERE
	app_id = 2
GROUP BY
	DAY (create_time)
```
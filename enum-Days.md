
### Days

`Monday`

`Tuesday`

`Wednesday`

`Thursday `

`Friday`

`Saturday`

`Sunday`  

### Combinations

`Week` (Monday - Friday)

`Weekend` (Saturday & Sunday)

`All` (Every day)

---
### Notes
`Days` is a set of bit fields, so you can use bitwise operations to easily specify which day you want.
#### Examples
`Days.Monday | Days.Friday` selects Monday and Friday.

`Days.Week & ~Days.Wednesday` selects Monday, Tuesday, Thursday and Friday.


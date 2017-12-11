# zerotier-cli

> Global L2 switch

- Join network:

`zerotier-cli join <network>`

- Leave network:

`zerotier-cli leave <network>`

- Allow/disallow zerotier to add routes and IP's:

`zerotier-cli set <network> allowManaged=true`

`zerotier-cli set <network> allowManaged=false`

- Allow/disallow zerotier to route global addresses:

`zerotier-cli set <network> allowGlobal=true`

`zerotier-cli set <network> allowGlobal=false`

- Allow/disallow zerotier to own default route:

`zerotier-cli set <network> allowDefault=true`

`zerotier-cli set <network> allowDefault=false`

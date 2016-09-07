*May be outdated

## /plot next
#### permission
 - plots.next

#### usage
 - /plot next [queue] [increment]
 - /plot next [increment]

If you are currently in a plot with a review you do not need to supply the queue arg
#### alias
/plot n
## /plot queue
#### permissions
 - plots.queue
 - plots.queue.create
 - plots.queue.server
 - plots.queue.world
 - plots.queue.command
 - plots.queue.info
 - plots.queue.list
 - plots.queue.all
 - plots.queue.delete
 - plots.queue.clear

#### usage
 - /plot queue create `<queue>`
 - /plot queue `<as|ds|addserver|delserver>` `<server>`
 - /plot queue `<aw|dw|addworld|delworld>` `<world>`
 - /plot queue `<ac|dc|addcmd|delcmd>` `<command>`
 - /plot queue list <queue> <pending|denied|approved|assigned|all> [page]
 - /plot queue `<info|i>` `<queue>`
 - /plot queue all (show a list of queues)
 - /plot queue `<delete|d>` `<queue>`
 - /plot queue clear `<queue>`

If you are currently in a plot with a review you do not need to supply the queue arg
#### alias
/plot q
## /plot review
#### permissions
 - plots.review
 - plots.review.approve
 - plots.review.reject
 - plots.review.transfer
 - plots.review.info
 - plots.review.assign
 - plots.review.list

#### usage
 - /plot review `<accept|allow|approve>`
 - /plot review `<r|deny|reject>`
 - /plot review `<t|transfer>`
 - /plot review `<i|info>`
 - /plot review list `<pending|denied|assigned|approve>` [page] 
 - /plot review assign `<player>`

#### alias
/plot r
## /plot submit
#### permissions
 - plots.submit
 - plots.submit.queue

#### usage
 - /plot submit [queue]

Create a queue called "default" if you want a default queue
#### alias
/plot s
## /plot sync
#### permission
 - plots.sync

#### usage
 - /plots sync

(will sync with database)
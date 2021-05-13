# Needs to handle exception while checkout [#587](https://github.com/shopizer-ecommerce/shopizer/issues/587)


## Issue Description and Requirements

The shoppizer frontend at the moment has an unintended bug which is that the end user can go directly to the checkout page without having any items in the shopping cart, this is not intendend and as such the website throws an error instead of redirecting the user to another page.

![1](https://media.discordapp.net/attachments/840574672998891524/842044764002320444/issue2Diagram.png)

Fig.1 Activity diagram of the intended flow

## Before the fix

![issue felippe](https://cdn.discordapp.com/attachments/840574672998891524/842349589633564702/ezgif.com-gif-maker.gif)

## After The fix


![issue felippe fixed](https://files.slack.com/files-pri/T01B4RL4YUV-F02218YQ06M/issuefelippefixed.gif)

## Problems found and the final design of the fix
This issue was pretty simple to fix, we just needed to first verify if the user has already had any kind of shopping cart, block the user from access the checkout page if he didn't have one and redirect the user to the shopping cart page.

![COmparison](https://media.discordapp.net/attachments/840574672998891524/842044761044549632/fix2.png?width=1440&height=174)
Fig.2 The developers did not do any kind of verificationin the file **ShoppingOrderController.java**


The Pull request can be found at [#588](https://github.com/shopizer-ecommerce/shopizer/pull/588)
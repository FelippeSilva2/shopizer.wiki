# Change language should stay on the same page [#418](https://github.com/shopizer-ecommerce/shopizer/issues/418)


## Issue Description and Requirements

The shoppizer frontend at the moment has an unintended bug which is that the end user when he changes the display language of the website gets redirected to the landing page of the website, instead of staying in the same page, which is the expected behaviour in comparison with most of the other websites of the same kind.

![](https://media.discordapp.net/attachments/840574672998891524/842044762458554438/issue1Diagram.png)

## Before the fix

![](https://github.com/TheFlipingNinja/submissionces/blob/main/issuepedro.gif)

## After The fix

![](https://github.com/TheFlipingNinja/submissionces/blob/main/issuepedrofixed.gif)

## Problems found and the final design of the fix
During the fix of this issue, we tried to find the source of the problem first of all we tried to find the controller for the jsp view we found out the problem was not a redirect there but an hardcoded value in the jsp file that would always redirect the user to the main page of the shopizzer instance.


To fix the problem we needed to dynamicaly add to the href tag the current url of the website to fix the problem.

![](https://media.discordapp.net/attachments/840574672998891524/842044765516464188/fix1.png)

The Pull request can be found at [#589](https://github.com/shopizer-ecommerce/shopizer/pull/589)
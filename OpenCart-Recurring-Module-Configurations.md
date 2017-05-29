Intro
------------
OpenCart has an integrated functionality for processing recurring transactions. In order to simplify the process of handling recurring payments, the recurring products cannot be ordered along with other products (recurring or non-recurring) and must be ordered separately, one per order. The quantity of a recurring product can be one or more. This restriction applies at the checkout using our extension.

Compatibility
------------
The extension is compatible with OpenCart version 2.2 and above.

Total Order Calculation
------------
On the order checkout, OpenCart calculates the total order price based on the product price, not on the recurring profile. In order the total of the initial order to match the recurring price (or the trial price, if defined) the product price should be adjusted to match the recurring price / trial price.

Payment Method Configuration
------------
The settings for the recurring payments appear on the **Recurring Payments** tabs on a compatible OpenCart setup (OpenCart version 2.2 and above).

The available settings are as follow:

* Recurring payments
  * __Recurring Payments__ - enables/disables placing new orders with recurring payments. This setting does not disable the re-billing of the existing orders with active recurring payments.
  * __Recurring Transaction Types__ (Checkout method only) - the transaction types for the Customers's Init Recurring Transaction session. The gateway will perform the first available transaction type.
  * __Recurring Transaction Type__ (Direct method only) - the transaction type for the Customers's Init Recurring Transaction session.
     * __Recurring__ - InitRecurringSale transaction
     * __Recurring 3D-Secure__ - InitRecurringSale3D transaction
  * __Recurring Token__ - optional recurring token.
  * __Processing time for re-billing__ - the total time in seconds allowed for re-billing recurring orders in a single execution of the cron / schtasks. If there is a re-billing in process while reaching this limit, it will try to continue and respectively the execution time will exceed the allowed time. This setting should not exceed the execution limit for the PHP script (max_execution_time) or other modules involved in the requests processing.
  * __Cron/schtasks last execution__ - the time of the last execution of the cron / schtasks. Not a setting, but an indicator for determining whether the cron / schtasks is running and triggering the recurring functionality as expected. Forbidden requests (originated from external IP addresses) are not logged and do not affect this indicator. A message **Cron/schtasks has not run yet in this field** means that the cron/schtasks has been never run and after the first successful execution it will be updated with the execution timestamp.
  * __Recurring Log__ - a log containing the re-billing transactions triggered by the cron/schtasks.

Creation of Recurring Profile
------------
Steps for creation of recurring profile in OpenCart:

* Login to the Admin Panel of OpenCart
* Go to ```Catalog``` -> ```Products``` -> ```Recurring Profile```
* Click on the ```+``` button and define the Recurring Profile by filling out the fields below:

  * __Name__ - This will be the name of the subscription or payment plan, such as “$35 per month or Discount Club.
  * __Sort Order__ - This is simply for putting your profiles into a certain order, to make your top picks easier to find.
  * __Status__ - You can enable or disable the profile here.
  * __Price__ - The actual price of the program or subscription. In this example, it is $39.99.
  * __Duration__ - The number of times a user will make a payment. Set to 0 if unlimited. If unlimited, the payments plan will continue until cancelled by you or the user. In the example, the duration is set to 12 months (for a yearly subscription).
  * __Cycle__ - The number that will be applied to your frequency option.
  * __Frequency__ - This option allows you to choose how often a user will make a payment. In the example, the cycle is "1," and the frequency is "month," causing the user to be billed monthly. If you wanted your customer to be billed every three weeks, you would choose "3" as the cycle, and "week" as the frequency.
  * __Trial Status__ - Here, you may enable or disable a free trial. If disabled, you may leave the following options blank.

* Optionally, if you would like to setup an initial/trial recurring profile, you will need to fill out the respective fields for the trial profile:

  * __Trial Price__ - The price of the subscription or payment plan during the trial period
  * __Trial Duration__ - The number of times a user will make a payment before the trial expires
  * __Trial Cycle__ - The number that will be applied to your trial frequency option
  * __Trial Frequency__ - How often the trial will cycle.

More info and examples on the creation of recurring profiles in OpenCart could be found in the OpenCart Documentation at http://docs.opencart.com/catalog/profile/

Setting periodical calls
------------
In order to re-bill the recurring profiles, an automated approach for making periodical calls on the following cron-handling URLs should be set: 

`http://<hostname>/index.php?route=payment/emerchantpay_direct/cron`

`http://<hostname>/index.php?route=payment/emerchantpay_checkout/cron`

Alternatively, secure URLs could be used instead:

`https://<hostname>/index.php?route=payment/emerchantpay_direct/cron`

`https://<hostname>/index.php?route=payment/emerchantpay_checkout/cron`

The frequency of the periodical calls could be set according to the specific requirements of each setup, but as a rule of thumb, every 30 minutes or every 1 hour would be a good choice if no other requirements are involved.

Periodical calls could be set up by using cron jobs on Linux/Mac or scheduled tasks on Windows.

Access restriction on the cron-handling URLs
------------
Since OpenCart (including all URLs handled by the OpenCart extensions) is normally publicly reachable, a restriction for accessing the cron-handling URLs is implemented to prevent possible external requests (i.e. requests originated from IP addresses other than 127.0.0.1). External requests could affect the normal operation of the extension, so they are silently ignored and not logged in the Cron Log. This means that only requests from the loopback IP address 127.0.0.1 are allowed to access the cron-handling URLs.

Cron Jobs Configuration
------------
Cron jobs ot Linux/Mac could be added by using the command **crontab -e** and adding the following lines in the crontab (cron schedule):

`0 * * * * curl -s http://<hostname>/index.php?route=payment/emerchantpay_direct/cron`

`0 * * * * curl -s http://<hostname>/index.php?route=payment/emerchantpay_checkout/cron`

More info on cron jobs is available at https://en.wikipedia.org/wiki/Cron.

Schtasks Configuration
------------
Scheduled Tasks on Windows could be added by using the **schtasks** command-line utility.

More info on schtasks is available at https://msdn.microsoft.com/en-us/library/windows/desktop/bb736357(v=vs.85).aspx

How recurring payments are handled by the module?
------------
When a cron-handling URL is called, the following steps are executed:

Step 1. Retrieval of the recurring orders of the respective payment method (Direct/Checkout) meeting all the following conditions:

1. Recurring is active
2. The order has any status, except statuses Canceled, Denied, Canceled Reversal, Refunded, Chargeback, Expired
3. The customer is active and approved
4. There is no payment made today for this recurring order

Step 2. Each of the recurring orders meeting all the conditions in Step 1. is evaluated against the specific recurring schedule and for those that need to be re-billed today go to Step 3.

Step 3. A **RecurringSale** transaction is made. If the transaction is approved, it is added in the transaction logs which does not allow further re-billing for the current due-date on this recurring order.
If the transaction is declined or in case of receiving status **error** from the Gateway, the recurring status is set to Cancelled which stops further re-billing on this recurring order.

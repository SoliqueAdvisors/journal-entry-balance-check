# Journal entry balance check

A single-page example of a journal entry balance check for finance teams and developers building accounting workflows. Open `index.html` in a browser to use it. The page runs locally and has no dependencies or server calls.

## Try the sample entry

The default example debits an expense for 12,500.50 and splits the credit between cash of 5,000.00 and a payable of 7,500.50. Select **Check balance** to compare the totals. Lower the payable to 7,500.49 to see how the tool flags a one-cent difference.

Enter amounts in a single currency, one amount per line. The check handles currencies with two decimal places. Each value is converted to an integer number of minor units before the tool sums them. For example, 0.10 and 0.20 add to exactly 0.30.

A balanced entry passes the arithmetic check. The reviewer still needs to confirm the ledger accounts, posting period, source documents, and approval.

Prepared for [Solique Advisors](https://soliqueadvisors.com/). See [Strategic Finance](https://soliqueadvisors.com/services/strategic-finance) for Solique’s accounting, reporting and finance operations services.

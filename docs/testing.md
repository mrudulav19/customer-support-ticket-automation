# Testing Documentation – Customer Support Ticket Automation

## 1. Testing Overview

The automation was tested to verify ticket creation, priority classification, routing and automated email notifications.

## 2. Test Scenarios

| Test Case | Priority | Expected Result |
|---|---|---|
| Damaged Product complaint | High | Urgent email notification |
| Payment Issue complaint | High | Urgent email notification |
| Delayed Delivery complaint | Medium | Normal confirmation email |
| Refund Request complaint | Medium | Normal confirmation email |

## 3. Testing Results

A total of four email tests were performed across both priority routes.

| Test Case | Result |
|---|---|
| High Priority – Test 1 | Passed |
| High Priority – Test 2 | Passed |
| Normal Priority – Test 1 | Passed |
| Normal Priority – Test 2 | Passed |

**Overall Result: 4/4 tests successful.**

## 4. Validations Performed

- Verified ticket ID generation.
- Verified priority classification.
- Verified router conditions.
- Verified high-priority email notifications.
- Verified normal-priority email notifications.
- Verified customer name and ticket details in email content.

## 5. Conclusion

All four test cases completed successfully. Both priority routes generated their corresponding customer email notifications.

The automation is functioning as expected for the tested scenarios.

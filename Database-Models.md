# Database Models

In this page, you will find the documentation on how data has been structured and what conventions and data types have been used.
## Model: Lead

<table>
  <tr>
    <th>Attribute</th>
    <th>Type</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td>user</td>
    <td>ForeignKey: User</td>
    <td>The name of the user.</td>
  </tr>
  <tr>
    <td>employer_name</td>
    <td>CharField</td>
    <td>Name of the Employer</td>
  </tr>
  <tr>
    <td>client_value</td>
    <td>CharField: Select</td>
    <td>High, mid or low value.</td>
  </tr>
  <tr>
    <td>client_address</td>
    <td>CharField</td>
    <td>The address of the client.</td>
  </tr>
  <tr>
    <td>contact_person</td>
    <td>CharField</td>
    <td>The one who contacts the client.</td>
  </tr>
  <tr>
    <td>pan_no</td>
    <td>CharField</td>
    <td>PAN no. of the client.</td>
  </tr>
  <tr>
    <td>billing_name</td>
    <td>CharField</td>
    <td>Legal name of the client for invoicing.</td>
  </tr>
  <tr>
    <td>service_type</td>
    <td>CharField: Select</td>
    <td>The type of service.</td>
  </tr>
  <tr>
    <td>post_type</td>
    <td>CharField: Select</td>
    <td>Top Jobs, Hot Jobs, F. Post, G.Post</td>
  </tr>
  <tr>
    <td>bulk</td>
    <td>BooleanField</td>
    <td>Selection or disselection of bulk.</td>
  </tr>
  <tr>
    <td>post_choice</td>
    <td>CharField: Select</td>
    <td>Days duration or Job unit</td>
  </tr>
  <tr>
    <td>last_communicated</td>
    <td>DateField</td>
    <td>The date of last communication.</td>
  </tr>
  <tr>
    <td>last_status</td>
    <td>CharField: Select</td>
    <td>Successful or unsuccessful.</td>
  </tr>
  <tr>
    <td>last_service_taken</td>
    <td>DateField</td>
    <td>The date of last service.</td>
  </tr>
  <tr>
    <td>last_service_name</td>
    <td>CharField</td>
    <td>The name of last service.</td>
  </tr>
  <tr>
    <td>amount</td>
    <td>IntegerField</td>
    <td>Inputs total amount.</td>
  </tr>
  <tr>
    <td>discount_entry</td>
    <td>CharField</td>
    <td>Can be Flat or in Percentage.</td>
  </tr>
  <tr>
    <td>discount</td>
    <td>IntegerField</td>
    <td>Calculation depending on discount_entry</td>
  </tr>
  <tr>
    <td>vat_percent</td>
    <td>PositiveIntegerField</td>
    <td>Defaults to 13%</td>
  </tr>
</table>

### Amount Calculation:
<p>Total Amount = Amount - Discount<p>
<p>VAT = 13% of Total Amount<p>
<p>Total Invoicing Amount = Total Amount + 13% of Total Amount<p>

## Model: ClientDetail
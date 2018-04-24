<h1 style="color:blue;">Results</h1>

<p> As visible from the table below, using the review text in combination with the numerical ratings hailed better results in terms of both RMSE and MAE. The HFT model performed the best with an RMSE of 1.1 on the whole  750K reviews, and an RMSE of 1.02 on 20K reviews. We did not run the Collaborative Filtering model or Latent  Dirichlet Allocation model on the 750K dataset.  Additionally, it is interesting to note that most of our  baseline methods (using only ratings) performed either  better or roughly the same on the larger dataset,  whereas the HFT model performed slightly worse.</p>

<style>
table {
    font-family: arial, sans-serif;
    border-collapse: collapse;
    width: 100%;
}

td, th {
    border: 1px solid #dddddd;
    text-align: left;
    padding: 8px;
}

tr:nth-child(even) {
    background-color: #dddddd;
}
</style>
</head>

<body>
<h2 style="color:blue;">Results on full dataset</h2>
<table>
  <tr>
    <th> </th>
    <th>Approach 0 (Global Mean) </th>
    <th>Approach 1 (Biases) </th>
    <th>Approach 2 (CF) </th>
    <th>Approach 3 (SVD) </th>
    <th>Approach 4 (LDA) </th>
    <th>Approach 5 (HFT) </th>
  </tr>
  <tr>
    <td>RMSE </td>
    <td>1.32 </td>
    <td>1.23 </td>
    <td>Mexico</td>
    <td>1.18 </td>
    <td>Francisco Chang </td>
    <td>1.1 </td>
  </tr>
  <tr>
    <td>MAE</td>
    <td>1.06 </td>
    <td>0.93 </td>
    <td>Mexico </td>
    <td>0.9127 </td>
    <td>Francisco Chang </td>
    <td>0.85 </td>
  </tr>
</table>

<h2 style="color:blue;">Results on small dataset</h2>
<table>
  <tr>
    <th> </th>
    <th>Approach 0 (Global Mean) </th>
    <th>Approach 1 (Biases) </th>
    <th>Approach 2 (CF) </th>
    <th>Approach 3 (SVD) </th>
    <th>Approach 4 (LDA) </th>
    <th>Approach 5 (HFT) </th>
  </tr>
  <tr>
    <td>RMSE </td>
    <td>1.26 </td>
    <td>1.37 </td>
    <td>1.33</td>
    <td>1.18 </td>
    <td>1.4 </td>
    <td>1.02 </td>
  </tr>
  <tr>
    <td>MAE</td>
    <td>0.98 </td>
    <td>1.00 </td>
    <td>0.93 </td>
    <td>0.91 </td>
    <td>1.03 </td>
    <td>0.76 </td>
  </tr>
</table>

</body>
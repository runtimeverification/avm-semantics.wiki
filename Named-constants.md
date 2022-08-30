# Named constants
These constants are usable, each group with specific opcodes, in Teal syntax, to specify various options, e.g. which transaction field to look up.

## `ecdsa_verify`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> Secp256k1  </td> <td> 7      </td> <td> :x: </td>  </tr>
<tr> <td> Secp256r1  </td> <td> 7      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `txn`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> Sender  </td> <td> 1      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> Fee  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> FirstValid  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> FirstValidTime  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> LastValid  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> Note  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> Lease  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> Receiver  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> Amount  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> CloseRemainderTo  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> VotePK  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> SelectionPK  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> VoteFirst  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> VoteLast  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> VoteKeyDilution  </td> <td> 1     </td> <td> :x: </td>  </tr>
<tr> <td> Type  </td> <td> 1     </td> <td> :heavy_check_mark: (as TxType) </td>  </tr>
<tr> <td> TypeEnum  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> XferAsset  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> AssetAmount  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> AssetSender  </td> <td> 1     </td> <td> :x: (Named AssetASender) </td>  </tr>
<tr> <td> AssetReceiver  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> AssetCloseTo  </td> <td> 1     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> GroupIndex  </td> <td> 1     </td> <td> :heavy_check_mark: (Group index corresponds with transaction ID) </td>  </tr>
<tr> <td> TxID  </td> <td> 1     </td> <td> Unsure </td>  </tr>
<tr> <td> ApplicationID  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> OnCompletion  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ApplicationArgs  </td> <td> 2     </td> <td> :heavy_check_mark: (I think ApplicationArgs need to always be Bytes when accessed from within the program) </td>  </tr>
<tr> <td> NumAppArgs  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> Accounts  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> NumAccounts  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ApprovalProgram  </td> <td> 2     </td> <td> :x: (Needs access to compiled Teal) </td>  </tr>
<tr> <td> ClearStateProgram  </td> <td> 2     </td> <td> :x: (Needs access to compiled Teal) </td>  </tr>
<tr> <td> RekeyTo  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> ConfigAsset  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetTotal  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetDecimals  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetDefaultFrozen  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetUnitName  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetName  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetURL  </td> <td> 2     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ConfigAssetMetadataHash  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> ConfigAssetManager  </td> <td> 2     </td> <td> :x: (Needs integration with other asset manager actions) </td>  </tr>
<tr> <td> ConfigAssetReserve  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> ConfigAssetFreeze  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> ConfigAssetClawback  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> FreezeAsset  </td> <td> 2     </td> <td> :x: (Asset freezing not implemented) </td>  </tr>
<tr> <td> FreezeAssetAccount  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> FreezeAssetFrozen  </td> <td> 2     </td> <td> :x: </td>  </tr>
<tr> <td> Assets  </td> <td> 3     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> NumAssets  </td> <td> 3     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> Applications  </td> <td> 3     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> NumApplications  </td> <td> 3     </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> GlobalNumUint  </td> <td> 3     </td> <td> :x: </td>  </tr>
<tr> <td> GlobalNumByteSlice  </td> <td> 3     </td> <td> :x: </td>  </tr>
<tr> <td> LocalNumUint  </td> <td> 3     </td> <td> :x: </td>  </tr>
<tr> <td> LocalNumByteSlice  </td> <td> 3     </td> <td> :x: </td>  </tr>
<tr> <td> ExtraProgramPages  </td> <td> 4     </td> <td> :x: (Needs accessor, and eventually check if compiled program fits?) </td>  </tr>
<tr> <td> Nonparticipation  </td> <td> 5     </td> <td> :x: </td>  </tr>
<tr> <td> Logs  </td> <td> 5     </td> <td> :x: </td>  </tr>
<tr> <td> NumLogs  </td> <td> 5     </td> <td> :x: </td>  </tr>
<tr> <td> CreatedAssetID  </td> <td> 5     </td> <td> :x: </td>  </tr>
<tr> <td> CreatedApplicationID  </td> <td> 5     </td> <td> :x: </td>  </tr>
<tr> <td> LastLog  </td> <td> 6     </td> <td> :x: </td>  </tr>
<tr> <td> StateProofPK  </td> <td> 6     </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `global`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> MinTxnFee  </td> <td> 1      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> MinBalance  </td> <td> 1      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> MaxTxnLife  </td> <td> 1      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> ZeroAddress  </td> <td> 1      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> GroupSize  </td> <td> 1      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> LogicSigVersion  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> Round  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> LatestTimestamp  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> CurrentApplicationID  </td> <td> 2      </td> <td> :heavy_check_mark: </td>  </tr>
<tr> <td> CreatorAddress  </td> <td> 3      </td> <td> :x: </td>  </tr>
<tr> <td> CurrentApplicationAddress  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> GroupID  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> OpcodeBudget  </td> <td> 6      </td> <td> :x: </td>  </tr>
<tr> <td> CallerApplicationID  </td> <td> 6      </td> <td> :x: </td>  </tr>
<tr> <td> CallerApplicationAddress  </td> <td> 6      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `base64_decode`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> URLEncoding  </td> <td> 7      </td> <td> :x: </td>  </tr>
<tr> <td> StdEncoding  </td> <td> 7      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `json_ref`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> JSONString  </td> <td> 7      </td> <td> :x: </td>  </tr>
<tr> <td> JSONUint64  </td> <td> 7      </td> <td> :x: </td>  </tr>
<tr> <td> JSONObject  </td> <td> 7      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `asset_holding_get`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> AssetBalance  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetFrozen  </td> <td> 2      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `asset_params_get`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> AssetTotal  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetDecimals  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetDefaultFrozen  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetUnitName  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetName  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetURL  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetMetadataHash  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetManager  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetReserve  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetFreeze  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetClawback  </td> <td> 2      </td> <td> :x: </td>  </tr>
<tr> <td> AssetCreator  </td> <td> 5      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `app_params_get`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> AppApprovalProgram  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppClearStateProgram  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppGlobalNumUint  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppGlobalNumByteSlice  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppLocalNumUint  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppLocalNumByteSlice  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppExtraProgramPages  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppCreator  </td> <td> 5      </td> <td> :x: </td>  </tr>
<tr> <td> AppAddress  </td> <td> 5      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `acct_params_get`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> AcctBalance  </td> <td> 6      </td> <td> :x: </td>  </tr>
<tr> <td> AcctMinBalance  </td> <td> 6      </td> <td> :x: </td>  </tr>
<tr> <td> AcctAuthAddr  </td> <td> 6      </td> <td> :x: </td>  </tr>
</tbody>
</table>

## `ecdsa_verify`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> Secp256k1  </td> <td>   7   </td> <td> :x: </td>  </tr>
<tr> <td> Secp256r1  </td> <td>    7  </td> <td> :x: </td>  </tr>
</tbody>
</table>


## `itxn_field`

<table>
<thead>
<tr> <th> Name        </th> <th> TEAL V </th> <th> Status </th>  </tr>
</thead>
<tbody>
<tr> <td> unknown  </td> <td>       </td> <td> :x: </td>  </tr>
<tr> <td> pay  </td> <td>       </td> <td> :x: </td>  </tr>
<tr> <td> keyreg  </td> <td>       </td> <td> :x: </td>  </tr>
<tr> <td> acfg  </td> <td>       </td> <td> :x: </td>  </tr>
<tr> <td> axfer  </td> <td>       </td> <td> :x: </td>  </tr>
<tr> <td> afrz  </td> <td>       </td> <td> :x: </td>  </tr>
<tr> <td> appl  </td> <td>       </td> <td> :x: </td>  </tr>
</tbody>
</table>
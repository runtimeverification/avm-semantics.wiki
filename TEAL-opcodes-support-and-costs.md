The purpose of the page is to keep track which opcodes are supported by our TEAL interpreter.

## Pseudo-ops

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> int i    </td> <td> ?      </td> <td> implemented, not tested </td> <td> ?   </td> </tr>
<tr> <td> byte b   </td> <td> ?      </td> <td> implemented, not tested </td> <td> ?  </td> </tr>
<tr> <td> addr a   </td> <td> ?      </td> <td> implemented, not tested </td> <td> ?   </td> </tr>
<tr> <td> method m </td> <td> ?      </td> <td> implemented, not tested </td> <td> ?   </td> </tr>
</tbody>
</table>


## TEAL v7

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> replace2 s         </td> <td> 7      </td> <td> not implemented </td> <td> 1   </td> </tr>
<tr> <td> replace3           </td> <td> 7      </td> <td> not implemented </td> <td> 1  </td> </tr>
<tr> <td> base64_decode e    </td> <td> 7      </td> <td> not implemented </td> <td> 1 + 1 per 16 bytes of A   </td> </tr>
<tr> <td> json_ref r         </td> <td> 7      </td> <td> not implemented </td> <td> 25 + 2 per 7 bytes of A   </td> </tr>
<tr> <td> ed25519verify_bare </td> <td> 7      </td> <td> not implemented </td> <td> 1900   </td> </tr>
<tr> <td> sha3_256           </td> <td> 7      </td> <td> not implemented </td> <td> 130   </td> </tr>
<tr> <td> vrf_verify s       </td> <td> 7      </td> <td> not implemented </td> <td> 5700   </td> </tr>
<tr> <td> block f            </td> <td> 7      </td> <td> not implemented </td> <td> 1   </td> </tr>
</tbody>
</table>

## TEAL v6

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> acct_params_get f  </td> <td> 6      </td> <td> not implemented </td> <td> 1   </td> </tr>
<tr> <td> bsqrt              </td> <td> 6      </td> <td> not implemented </td> <td> 40  </td> </tr>
<tr> <td> divw               </td> <td> 6      </td> <td> not implemented </td> <td> 1   </td> </tr>
<tr> <td> itxn_next          </td> <td> 6      </td> <td> implemented, not tested </td> <td> 1   </td> </tr>
<tr> <td> gitxn t f          </td> <td> 6      </td> <td> implemented, not tested </td> <td> 1   </td> </tr>
<tr> <td> gitxna t f i       </td> <td> 6      </td> <td> implemented, not tested </td> <td> 1   </td> </tr>
<tr> <td> gloadss            </td> <td> 6      </td> <td> implemented, not tested </td> <td> 1   </td> </tr>
<tr> <td> itxnas f           </td> <td> 6      </td> <td> not implemented </td> <td> 1   </td> </tr>
<tr> <td> gitxnas t f        </td> <td> 6      </td> <td> not implemented </td> <td> 1   </td> </tr>
</tbody>
</table>

## TEAL v5

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> ecdsa_verify       </td> <td> 5      </td> <td> not implemented </td> <td> 1700   </td> </tr>
<tr> <td> ecdsa_pk_decompress</td> <td> 5      </td> <td> not implemented </td> <td> 650    </td> </tr>
<tr> <td> ecdsa_pk_recover   </td> <td> 5      </td> <td> not implemented </td> <td> 2000   </td> </tr>
<tr> <td> loads              </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> stores             </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> cover              </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> uncover            </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> extract            </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> extract3           </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> extract_uint16     </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> extract_uint32     </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> extract_uint64     </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> app_params_get     </td> <td> 5      </td> <td> not implemented </td> <td> 1      </td> </tr>
<tr> <td> log                </td> <td> 5      </td> <td> tested (unit)   </td> <td> 1      </td> </tr>
<tr> <td> itxn_begin         </td> <td> 5      </td> <td> implemented, not tested </td> <td> 1      </td> </tr>
<tr> <td> itxn_field         </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> itxn_submit        </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> itxn               </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> itxna              </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> txnas              </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> gtxnas             </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> gtxnsas            </td> <td> 5      </td> <td> implemented, not tested   </td> <td> 1      </td> </tr>
<tr> <td> args               </td> <td> 5      </td> <td> not implemented (logic sig specific)   </td> <td> 1      </td> </tr>
</tbody>
</table>

## TEAL v4

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> divmodw           </td> <td> 4      </td> <td> implemented, not tested </td> <td> 20      </td> </tr>
<tr> <td> gload t i         </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> gloads i          </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1     </td> </tr>
<tr> <td> gaid t            </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> gaids             </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> callsub target    </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> retsub            </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> shl               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> shr               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> sqrt              </td> <td> 4      </td> <td> implemented, but is currently too slow on symbolic execution </td> <td> 4      </td> </tr>
<tr> <td> bitlen            </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> exp               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> expw              </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b+                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 10     </td> </tr>
<tr> <td> b-                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 10     </td> </tr>
<tr> <td> b/                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 20     </td> </tr>
<tr> <td> b*                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 20     </td> </tr>
<tr> <td> b<                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b>                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b<=               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b>=               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b==               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b!=               </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> b%                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 20     </td> </tr>
<tr> <td> b|                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 6      </td> </tr>
<tr> <td> b&                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 6      </td> </tr>
<tr> <td> b^                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 6      </td> </tr>
<tr> <td> b~                </td> <td> 4      </td> <td> tested (unit)           </td> <td> 4      </td> </tr>
<tr> <td> bzero             </td> <td> 4      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
</tbody>
</table>

## TEAL v3

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> gtxns f           </td> <td> 3      </td> <td> tested (unit), but not for all fields </td> <td> 1      </td> </tr>
<tr> <td> gtxnsa f i        </td> <td> 3      </td> <td> tested (unit), but not for all fields </td> <td> 1      </td> </tr>
<tr> <td> assert            </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> dig n             </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> swap              </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> select            </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> getbit            </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> setbit            </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> getbyte           </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> setbyte           </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> min_balance       </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> pushbytes bytes   </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
<tr> <td> pushint uint      </td> <td> 3      </td> <td> tested (unit) </td> <td> 1      </td> </tr>
</tbody>
</table>

## TEAL v2

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Status </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> addw                 </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> txna f i             </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> gtxna t f i          </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> concat               </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> substring s e        </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> substring3           </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> dup2                 </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> balance              </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_opted_in         </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_local_get        </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_local_get_ex     </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_global_get       </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_global_get_ex    </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_local_put        </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_global_put       </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_local_del        </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> app_global_del       </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> asset_holding_get i  </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> asset_params_get i   </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> return               </td> <td> 2      </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> bnz target           </td> <td> 2 (4)  </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> bz target            </td> <td> 2 (4)  </td> <td> tested (unit) </td> <td> 1 </td> </tr>
<tr> <td> b target             </td> <td> 2 (4)  </td> <td> tested (unit) </td> <td> 1 </td> </tr>
</tbody>
</table>

## TEAL v1

<table>
<thead>
<tr> <th> Opcode        </th> <th> TEAL V </th> <th> Supported </th> <th> Cost </th>  </tr>
</thead>
<tbody>
<tr> <td> err           </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> sha256        </td> <td> 1      </td> <td> implemented, not tested </td> <td> 35     </td> </tr>
<tr> <td> keccak256     </td> <td> 1      </td> <td> implemented, not tested </td> <td> 130    </td> </tr>
<tr> <td> sha512_256    </td> <td> 1      </td> <td> implemented, not tested </td> <td> 45     </td> </tr>
<tr> <td> ed25519verify </td> <td> 1      </td> <td> not implemented         </td> <td> 1900   </td> </tr>
<tr> <td> +             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> -             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> /             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> *             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> <             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> >             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> <=            </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> >=            </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> &&            </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> ||            </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> ==            </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> !=            </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> !             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> len           </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> itob          </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> btoi          </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> %             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> |             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> &             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> ^             </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> ~             </td> <td> 1      </td> <td> implemented, but might be incorrectly handling signedness (check all bit arithmetic operators too) </td> <td> 1      </td> </tr>
<tr> <td> mulw          </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> intcblock     </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> intc i        </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> intc_0 i      </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> intc_1        </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> intc_2        </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> intc_3        </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> bytecblock    </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> bytec i       </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> bytec_0       </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> bytec_1       </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> bytec_2       </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> bytec_3       </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> arg n         </td> <td> 1      </td> <td> not implemented (logic sig specific) </td> <td> 1      </td> </tr>
<tr> <td> arg_0         </td> <td> 1      </td> <td> not implemented (logic sig specific) </td> <td> 1      </td> </tr>
<tr> <td> arg_1         </td> <td> 1      </td> <td> not implemented (logic sig specific) </td> <td> 1      </td> </tr>
<tr> <td> arg_2         </td> <td> 1      </td> <td> not implemented (logic sig specific) </td> <td> 1      </td> </tr>
<tr> <td> arg_3         </td> <td> 1      </td> <td> not implemented (logic sig specific) </td> <td> 1      </td> </tr>
<tr> <td> txn f         </td> <td> 1      </td> <td> tested (unit), but not for all fields </td> <td> 1      </td> </tr>
<tr> <td> global f      </td> <td> 1      </td> <td> tested (unit), but not for all fields </td> <td> 1      </td> </tr>
<tr> <td> gtxn t f      </td> <td> 1      </td> <td> tested (unit), but not for all fields </td> <td> 1      </td> </tr>
<tr> <td> load i        </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> store i       </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> pop           </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
<tr> <td> dup           </td> <td> 1      </td> <td> tested (unit)           </td> <td> 1      </td> </tr>
</tbody>
</table>

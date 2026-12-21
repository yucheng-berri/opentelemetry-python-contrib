# API cells, Before (138337812b1)


`TA`, `PU`, `OA` and `VK` are the personal keys of team-admin, plain-user, org-admin and viewer from the seed, and `TA_FULL`, `TA_MGMT`, `TA_RO`, `TA_FULL_D`, `TA_MGMT_B`, `PU_MGMT`, `OA_MGMT` and `ADM_MGMT` are the seeded keys with those aliases

```
## refusals
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/service-account/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"detail":{"error":"Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead."}}
$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_FULL'","allowed_routes":["management_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT'","allowed_routes":[]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_RO'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $PU" -H "Content-Type: application/json" -d '{"key":"'$PU_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $OA" -H "Content-Type: application/json" -d '{"key":"'$OA_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $PU" -H "Content-Type: application/json" -d '{"key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` on a key. Use `key_type` to pick a preset route bucket instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $OA" -H "Content-Type: application/json" -d '{"team_id":"org-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 400
{"error":{"message":"User=org-admin not assigned to team=org-team","type":"invalid_request_error","param":null,"code":"400"}}
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $VK" -H "Content-Type: application/json" -d '{"key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"user not allowed to access this route, role= proxy_admin_viewer. Trying to access: /key/generate","type":"auth_error","param":null,"code":"403"}}
## allowed
$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"default"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"default","allowed_routes":[],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"llm_api"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"llm_api","allowed_routes":["llm_api_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"read_only"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"read_only","allowed_routes":["info_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_FULL_D'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":"ta-full-d","key_type":"default","allowed_routes":["llm_api_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT_B'","max_budget":5}' -o $R -w 'HTTP %{http_code}\n'; jq -c '{key_alias, max_budget, allowed_routes}' $R
HTTP 200
{"key_alias":"ta-mgmt-b","max_budget":5.0,"allowed_routes":["management_routes"]}

$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT_B'","allowed_routes":["management_routes"],"max_budget":6}' -o $R -w 'HTTP %{http_code}\n'; jq -c '{key_alias, max_budget, allowed_routes}' $R
HTTP 200
{"key_alias":"ta-mgmt-b","max_budget":6.0,"allowed_routes":["management_routes"]}

$ curl -s -X POST http://localhost:20611/key/generate -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"management","allowed_routes":["management_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20611/key/update -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" -d '{"key":"'$ADM_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":"adm-mgmt","key_type":"management","allowed_routes":["llm_api_routes"],"team_id":null}

## the team admin's AI APIs key calls a real model
$ curl -s http://localhost:20611/v1/chat/completions -H "Authorization: Bearer $LLM_KEY" -H "Content-Type: application/json" -d '{"model":"gpt-5.4-mini","messages":[{"role":"user","content":"Reply with the word ready"}]}' -o $R -w 'HTTP %{http_code}\n'; jq -c '{model, content: .choices[0].message.content, usage: {prompt_tokens: .usage.prompt_tokens, completion_tokens: .usage.completion_tokens}}' $R
HTTP 200
{"model":"gpt-5.4-mini","content":"ready","usage":{"prompt_tokens":11,"completion_tokens":4}}

$ curl -s "http://localhost:20611/key/info?key=$LLM_KEY" -H "Authorization: Bearer $LITELLM_MASTER_KEY" -o $R -w 'HTTP %{http_code}\n'; jq -c '{key_alias: .info.key_alias, key_type: .info.key_type, allowed_routes: .info.allowed_routes, spend: .info.spend}' $R
HTTP 200
{"key_alias":"ta-llm-api-live","key_type":"llm_api","allowed_routes":["llm_api_routes"],"spend":0.0}
```

# API cells, After (cf9317d5400)


```
## refusals
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` or use the `management` key type on a key. Use `key_type` `default`, `llm_api` or `read_only` instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` or use the `management` key type on a key. Use `key_type` `default`, `llm_api` or `read_only` instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` or use the `management` key type on a key. Use `key_type` `default`, `llm_api` or `read_only` instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/service-account/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"detail":{"error":"Only proxy admins can set `allowed_routes` or use the `management` key type on a key. Use `key_type` `default`, `llm_api` or `read_only` instead."}}
$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_FULL'","allowed_routes":["management_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `management_routes` or custom `allowed_routes` on a key, or change the routes of a Management, Read Only or custom-routes key.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `management_routes` or custom `allowed_routes` on a key, or change the routes of a Management, Read Only or custom-routes key.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT'","allowed_routes":[]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `management_routes` or custom `allowed_routes` on a key, or change the routes of a Management, Read Only or custom-routes key.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_RO'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `management_routes` or custom `allowed_routes` on a key, or change the routes of a Management, Read Only or custom-routes key.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $PU" -H "Content-Type: application/json" -d '{"key":"'$PU_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `management_routes` or custom `allowed_routes` on a key, or change the routes of a Management, Read Only or custom-routes key.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $OA" -H "Content-Type: application/json" -d '{"key":"'$OA_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `management_routes` or custom `allowed_routes` on a key, or change the routes of a Management, Read Only or custom-routes key.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $PU" -H "Content-Type: application/json" -d '{"key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"{'error': 'Only proxy admins can set `allowed_routes` or use the `management` key type on a key. Use `key_type` `default`, `llm_api` or `read_only` instead.'}","type":"auth_error","param":null,"code":"403"}}
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $OA" -H "Content-Type: application/json" -d '{"team_id":"org-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 400
{"error":{"message":"User=org-admin not assigned to team=org-team","type":"invalid_request_error","param":null,"code":"400"}}
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $VK" -H "Content-Type: application/json" -d '{"key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; cat $R
HTTP 403
{"error":{"message":"user not allowed to access this route, role= proxy_admin_viewer. Trying to access: /key/generate","type":"auth_error","param":null,"code":"403"}}
## allowed
$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"default"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"default","allowed_routes":[],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"llm_api"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"llm_api","allowed_routes":["llm_api_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"read_only"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"read_only","allowed_routes":["info_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_FULL_D'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":"ta-full-d","key_type":"default","allowed_routes":["llm_api_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT_B'","max_budget":5}' -o $R -w 'HTTP %{http_code}\n'; jq -c '{key_alias, max_budget, allowed_routes}' $R
HTTP 200
{"key_alias":"ta-mgmt-b","max_budget":5.0,"allowed_routes":["management_routes"]}

$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $TA" -H "Content-Type: application/json" -d '{"key":"'$TA_MGMT_B'","allowed_routes":["management_routes"],"max_budget":6}' -o $R -w 'HTTP %{http_code}\n'; jq -c '{key_alias, max_budget, allowed_routes}' $R
HTTP 200
{"key_alias":"ta-mgmt-b","max_budget":6.0,"allowed_routes":["management_routes"]}

$ curl -s -X POST http://localhost:20612/key/generate -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" -d '{"team_id":"research-team","key_type":"management"}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":null,"key_type":"management","allowed_routes":["management_routes"],"team_id":"research-team"}

$ curl -s -X POST http://localhost:20612/key/update -H "Authorization: Bearer $LITELLM_MASTER_KEY" -H "Content-Type: application/json" -d '{"key":"'$ADM_MGMT'","allowed_routes":["llm_api_routes"]}' -o $R -w 'HTTP %{http_code}\n'; jq -c "{key_alias, key_type, allowed_routes, team_id}" $R
HTTP 200
{"key_alias":"adm-mgmt","key_type":"management","allowed_routes":["llm_api_routes"],"team_id":null}

## the team admin's AI APIs key calls a real model
$ curl -s http://localhost:20612/v1/chat/completions -H "Authorization: Bearer $LLM_KEY" -H "Content-Type: application/json" -d '{"model":"gpt-5.4-mini","messages":[{"role":"user","content":"Reply with the word ready"}]}' -o $R -w 'HTTP %{http_code}\n'; jq -c '{model, content: .choices[0].message.content, usage: {prompt_tokens: .usage.prompt_tokens, completion_tokens: .usage.completion_tokens}}' $R
HTTP 200
{"model":"gpt-5.4-mini","content":"ready","usage":{"prompt_tokens":11,"completion_tokens":4}}

$ curl -s "http://localhost:20612/key/info?key=$LLM_KEY" -H "Authorization: Bearer $LITELLM_MASTER_KEY" -o $R -w 'HTTP %{http_code}\n'; jq -c '{key_alias: .info.key_alias, key_type: .info.key_type, allowed_routes: .info.allowed_routes, spend: .info.spend}' $R
HTTP 200
{"key_alias":"ta-llm-api-live","key_type":"llm_api","allowed_routes":["llm_api_routes"],"spend":0.00002625}
```

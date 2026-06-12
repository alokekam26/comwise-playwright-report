# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: smoke/Workflow/validation-panel.spec.js >> @smoke Workflows - Validation Panel >> @P0 WF_200 - Validation panel shows all errors
- Location: tests/smoke/Workflow/validation-panel.spec.js:63:3

# Error details

```
TimeoutError: page.waitForLoadState: Timeout 30000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=e4]:
  - complementary [ref=e5]:
    - generic [ref=e6]:
      - generic [ref=e7]: ComWise
      - button "Collapse sidebar" [ref=e8] [cursor=pointer]:
        - img [ref=e9]
    - generic [ref=e11]:
      - generic [ref=e12]: Conversations
      - link "Inbox" [ref=e13] [cursor=pointer]:
        - /url: /admin/dashboard
        - img [ref=e14]
        - generic [ref=e17]: Inbox
      - link "Tickets 98" [ref=e18] [cursor=pointer]:
        - /url: /admin/dashboard?tab=tickets
        - img [ref=e19]
        - generic [ref=e21]: Tickets
        - generic [ref=e22]: "98"
      - link "Assigned to me" [ref=e23] [cursor=pointer]:
        - /url: /admin/dashboard?tab=assignedchats
        - img [ref=e24]
        - generic [ref=e26]: Assigned to me
      - link "Unanswered" [ref=e27] [cursor=pointer]:
        - /url: /admin/dashboard?tab=questions
        - img [ref=e28]
        - generic [ref=e31]: Unanswered
      - link "Resolved" [ref=e32] [cursor=pointer]:
        - /url: /admin/dashboard?tab=resolved
        - img [ref=e33]
        - generic [ref=e36]: Resolved
    - generic [ref=e37]:
      - generic [ref=e38]: Build
      - link "Knowledge Base" [ref=e39] [cursor=pointer]:
        - /url: /admin/knowledge-base
        - img [ref=e40]
        - generic [ref=e43]: Knowledge Base
      - link "AI Personas" [ref=e44] [cursor=pointer]:
        - /url: /admin/personas
        - img [ref=e45]
        - generic [ref=e48]: AI Personas
      - link "AI Configuration" [ref=e49] [cursor=pointer]:
        - /url: /admin/ai-config
        - img [ref=e50]
        - generic [ref=e51]: AI Configuration
      - link "Workflows" [active] [ref=e52] [cursor=pointer]:
        - /url: /admin/workflows
        - img [ref=e53]
        - generic [ref=e57]: Workflows
      - link "Executions" [ref=e58] [cursor=pointer]:
        - /url: /admin/executions
        - img [ref=e59]
        - generic [ref=e61]: Executions
      - link "Tools" [ref=e62] [cursor=pointer]:
        - /url: /admin/tools
        - img [ref=e63]
        - generic [ref=e65]: Tools
      - link "Automation" [ref=e66] [cursor=pointer]:
        - /url: /admin/automation
        - img [ref=e67]
        - generic [ref=e69]: Automation
    - generic [ref=e70]:
      - generic [ref=e71]: Engage
      - link "Campaigns" [ref=e72] [cursor=pointer]:
        - /url: /admin/campaigns
        - img [ref=e73]
        - generic [ref=e76]: Campaigns
      - link "Templates" [ref=e77] [cursor=pointer]:
        - /url: /admin/templates
        - img [ref=e78]
        - generic [ref=e81]: Templates
      - link "WhatsApp Templates" [ref=e82] [cursor=pointer]:
        - /url: /admin/wa-templates
        - img [ref=e83]
        - generic [ref=e85]: WhatsApp Templates
      - link "Demos" [ref=e86] [cursor=pointer]:
        - /url: /admin/demos
        - img [ref=e87]
        - generic [ref=e89]: Demos
      - link "Widget Settings" [ref=e90] [cursor=pointer]:
        - /url: /admin/widget
        - img [ref=e91]
        - generic [ref=e96]: Widget Settings
    - generic [ref=e97]:
      - generic [ref=e98]: Insights
      - link "Analytics" [ref=e99] [cursor=pointer]:
        - /url: /admin/analytics
        - img [ref=e100]
        - generic [ref=e102]: Analytics
      - link "Agent Productivity" [ref=e103] [cursor=pointer]:
        - /url: /admin/agent-productivity
        - img [ref=e104]
        - generic [ref=e109]: Agent Productivity
      - link "CSAT" [ref=e110] [cursor=pointer]:
        - /url: /admin/csat
        - img [ref=e111]
        - generic [ref=e114]: CSAT
    - generic [ref=e115]:
      - generic [ref=e116]: Manage
      - link "Teams" [ref=e117] [cursor=pointer]:
        - /url: /admin/teams
        - img [ref=e118]
        - generic [ref=e123]: Teams
      - link "Integrations" [ref=e124] [cursor=pointer]:
        - /url: /admin/integrations
        - img [ref=e125]
        - generic [ref=e127]: Integrations
      - link "Billing" [ref=e128] [cursor=pointer]:
        - /url: /admin/billing
        - img [ref=e129]
        - generic [ref=e132]: Billing
      - link "Settings" [ref=e133] [cursor=pointer]:
        - /url: /admin/settings
        - img [ref=e134]
        - generic [ref=e137]: Settings
    - generic [ref=e138]:
      - generic [ref=e139]: Demo
      - link "UI Showcase" [ref=e140] [cursor=pointer]:
        - /url: /admin/ui-showcase
        - img [ref=e141]
        - generic [ref=e144]: UI Showcase
  - generic [ref=e145]:
    - banner [ref=e146]:
      - generic [ref=e147]:
        - generic [ref=e148]:
          - generic [ref=e149]:
            - link "Admin" [ref=e150] [cursor=pointer]:
              - /url: /admin/dashboard
            - generic [ref=e151]: /
          - generic [ref=e153]: Workflows
        - heading "Workflows" [level=1] [ref=e154]
      - generic [ref=e155]:
        - generic [ref=e156]:
          - img [ref=e157]
          - textbox "Search… (⌘K)" [ref=e160]
        - button "Notifications" [ref=e162] [cursor=pointer]:
          - img [ref=e163]
          - generic [ref=e166]: 9+
        - generic [ref=e167]:
          - button "Theme" [ref=e169] [cursor=pointer]:
            - img [ref=e170]
          - button "Testing" [ref=e173] [cursor=pointer]:
            - img [ref=e174]
            - generic [ref=e179]: Testing
            - img [ref=e180]
          - button "B Business Owner" [ref=e183] [cursor=pointer]:
            - generic [ref=e184]: B
            - generic [ref=e185]: Business Owner
            - img [ref=e186]
    - main [ref=e188]:
      - generic [ref=e189]:
        - generic [ref=e190]:
          - generic [ref=e191]:
            - button "All" [ref=e192] [cursor=pointer]
            - button "Draft" [ref=e193] [cursor=pointer]
            - button "Published" [ref=e194] [cursor=pointer]
            - button "Archived" [ref=e195] [cursor=pointer]
          - generic [ref=e196]:
            - button "Web only" [ref=e197] [cursor=pointer]:
              - img [ref=e198]
              - text: Web only
            - button "WhatsApp" [ref=e201] [cursor=pointer]:
              - img [ref=e202]
              - text: WhatsApp
            - button "AI Callable" [ref=e204] [cursor=pointer]:
              - img [ref=e205]
              - text: AI Callable
          - generic [ref=e207]:
            - generic [ref=e208]:
              - img [ref=e209]
              - textbox "Search workflows..." [ref=e211]
            - button "New workflow" [ref=e212] [cursor=pointer]:
              - img [ref=e213]
              - text: New workflow
        - generic [ref=e214]:
          - table [ref=e216]:
            - rowgroup [ref=e217]:
              - row "Name Status Channel Executions Created Actions" [ref=e218]:
                - columnheader "Name" [ref=e219]
                - columnheader "Status" [ref=e220]
                - columnheader "Channel" [ref=e221]
                - columnheader "Executions" [ref=e222]
                - columnheader "Created" [ref=e223]
                - columnheader "Actions" [ref=e224]
            - rowgroup [ref=e225]:
              - row "E2E Save Clears 1781260253069 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e226] [cursor=pointer]:
                - cell "E2E Save Clears 1781260253069" [ref=e227]:
                  - generic [ref=e229]: E2E Save Clears 1781260253069
                - cell "Draft" [ref=e230]:
                  - generic [ref=e231]: Draft
                - cell "Web" [ref=e232]:
                  - generic "Web Chat" [ref=e234]:
                    - img [ref=e235]
                    - generic [ref=e238]: Web
                - cell "0" [ref=e239]
                - cell "12/06/2026" [ref=e240]
                - cell "Archive Duplicate Delete" [ref=e241]:
                  - generic [ref=e242]:
                    - button [disabled] [ref=e244]:
                      - img [ref=e245]
                    - button [disabled] [ref=e248]:
                      - img [ref=e249]
                    - generic [ref=e251]:
                      - button [ref=e252]:
                        - img [ref=e253]
                      - generic: Archive
                    - generic [ref=e255]:
                      - button [ref=e256]:
                        - img [ref=e257]
                      - generic: Duplicate
                    - generic [ref=e259]:
                      - button [ref=e260]:
                        - img [ref=e261]
                      - generic: Delete
              - row "E2E Chat WF 1781259688909 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e263] [cursor=pointer]:
                - cell "E2E Chat WF 1781259688909 v1" [ref=e264]:
                  - generic [ref=e265]:
                    - generic [ref=e266]: E2E Chat WF 1781259688909
                    - generic [ref=e267]: v1
                - cell "Published" [ref=e268]:
                  - generic [ref=e269]: Published
                - cell "Web" [ref=e270]:
                  - generic "Web Chat" [ref=e272]:
                    - img [ref=e273]
                    - generic [ref=e276]: Web
                - cell "0" [ref=e277]
                - cell "12/06/2026" [ref=e278]
                - cell "Share Link Archive Duplicate Delete" [ref=e279]:
                  - generic [ref=e280]:
                    - generic [ref=e281]:
                      - button [ref=e282]:
                        - img [ref=e283]
                      - generic: Share Link
                    - button [disabled] [ref=e286]:
                      - img [ref=e287]
                    - button [disabled] [ref=e290]:
                      - img [ref=e291]
                    - generic [ref=e293]:
                      - button [ref=e294]:
                        - img [ref=e295]
                      - generic: Archive
                    - generic [ref=e297]:
                      - button [ref=e298]:
                        - img [ref=e299]
                      - generic: Duplicate
                    - generic [ref=e301]:
                      - button [ref=e302]:
                        - img [ref=e303]
                      - generic: Delete
              - row "E2E Edges 1781259628822 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e305] [cursor=pointer]:
                - cell "E2E Edges 1781259628822" [ref=e306]:
                  - generic [ref=e308]: E2E Edges 1781259628822
                - cell "Draft" [ref=e309]:
                  - generic [ref=e310]: Draft
                - cell "Web" [ref=e311]:
                  - generic "Web Chat" [ref=e313]:
                    - img [ref=e314]
                    - generic [ref=e317]: Web
                - cell "0" [ref=e318]
                - cell "12/06/2026" [ref=e319]
                - cell "Archive Duplicate Delete" [ref=e320]:
                  - generic [ref=e321]:
                    - button [disabled] [ref=e323]:
                      - img [ref=e324]
                    - button [disabled] [ref=e327]:
                      - img [ref=e328]
                    - generic [ref=e330]:
                      - button [ref=e331]:
                        - img [ref=e332]
                      - generic: Archive
                    - generic [ref=e334]:
                      - button [ref=e335]:
                        - img [ref=e336]
                      - generic: Duplicate
                    - generic [ref=e338]:
                      - button [ref=e339]:
                        - img [ref=e340]
                      - generic: Delete
              - row "E2E Chat WF 1781259611374 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e342] [cursor=pointer]:
                - cell "E2E Chat WF 1781259611374 v1" [ref=e343]:
                  - generic [ref=e344]:
                    - generic [ref=e345]: E2E Chat WF 1781259611374
                    - generic [ref=e346]: v1
                - cell "Published" [ref=e347]:
                  - generic [ref=e348]: Published
                - cell "Web" [ref=e349]:
                  - generic "Web Chat" [ref=e351]:
                    - img [ref=e352]
                    - generic [ref=e355]: Web
                - cell "0" [ref=e356]
                - cell "12/06/2026" [ref=e357]
                - cell "Share Link Archive Duplicate Delete" [ref=e358]:
                  - generic [ref=e359]:
                    - generic [ref=e360]:
                      - button [ref=e361]:
                        - img [ref=e362]
                      - generic: Share Link
                    - button [disabled] [ref=e365]:
                      - img [ref=e366]
                    - button [disabled] [ref=e369]:
                      - img [ref=e370]
                    - generic [ref=e372]:
                      - button [ref=e373]:
                        - img [ref=e374]
                      - generic: Archive
                    - generic [ref=e376]:
                      - button [ref=e377]:
                        - img [ref=e378]
                      - generic: Duplicate
                    - generic [ref=e380]:
                      - button [ref=e381]:
                        - img [ref=e382]
                      - generic: Delete
              - row "E2E Save Clears 1781253414025 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e384] [cursor=pointer]:
                - cell "E2E Save Clears 1781253414025" [ref=e385]:
                  - generic [ref=e387]: E2E Save Clears 1781253414025
                - cell "Draft" [ref=e388]:
                  - generic [ref=e389]: Draft
                - cell "Web" [ref=e390]:
                  - generic "Web Chat" [ref=e392]:
                    - img [ref=e393]
                    - generic [ref=e396]: Web
                - cell "0" [ref=e397]
                - cell "12/06/2026" [ref=e398]
                - cell "Archive Duplicate Delete" [ref=e399]:
                  - generic [ref=e400]:
                    - button [disabled] [ref=e402]:
                      - img [ref=e403]
                    - button [disabled] [ref=e406]:
                      - img [ref=e407]
                    - generic [ref=e409]:
                      - button [ref=e410]:
                        - img [ref=e411]
                      - generic: Archive
                    - generic [ref=e413]:
                      - button [ref=e414]:
                        - img [ref=e415]
                      - generic: Duplicate
                    - generic [ref=e417]:
                      - button [ref=e418]:
                        - img [ref=e419]
                      - generic: Delete
              - row "E2E Node Config 1781252967759 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e421] [cursor=pointer]:
                - cell "E2E Node Config 1781252967759" [ref=e422]:
                  - generic [ref=e424]: E2E Node Config 1781252967759
                - cell "Draft" [ref=e425]:
                  - generic [ref=e426]: Draft
                - cell "Web" [ref=e427]:
                  - generic "Web Chat" [ref=e429]:
                    - img [ref=e430]
                    - generic [ref=e433]: Web
                - cell "0" [ref=e434]
                - cell "12/06/2026" [ref=e435]
                - cell "Archive Duplicate Delete" [ref=e436]:
                  - generic [ref=e437]:
                    - button [disabled] [ref=e439]:
                      - img [ref=e440]
                    - button [disabled] [ref=e443]:
                      - img [ref=e444]
                    - generic [ref=e446]:
                      - button [ref=e447]:
                        - img [ref=e448]
                      - generic: Archive
                    - generic [ref=e450]:
                      - button [ref=e451]:
                        - img [ref=e452]
                      - generic: Duplicate
                    - generic [ref=e454]:
                      - button [ref=e455]:
                        - img [ref=e456]
                      - generic: Delete
              - row "E2E Chat WF 1781252957696 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e458] [cursor=pointer]:
                - cell "E2E Chat WF 1781252957696 v1" [ref=e459]:
                  - generic [ref=e460]:
                    - generic [ref=e461]: E2E Chat WF 1781252957696
                    - generic [ref=e462]: v1
                - cell "Published" [ref=e463]:
                  - generic [ref=e464]: Published
                - cell "Web" [ref=e465]:
                  - generic "Web Chat" [ref=e467]:
                    - img [ref=e468]
                    - generic [ref=e471]: Web
                - cell "0" [ref=e472]
                - cell "12/06/2026" [ref=e473]
                - cell "Share Link Archive Duplicate Delete" [ref=e474]:
                  - generic [ref=e475]:
                    - generic [ref=e476]:
                      - button [ref=e477]:
                        - img [ref=e478]
                      - generic: Share Link
                    - button [disabled] [ref=e481]:
                      - img [ref=e482]
                    - button [disabled] [ref=e485]:
                      - img [ref=e486]
                    - generic [ref=e488]:
                      - button [ref=e489]:
                        - img [ref=e490]
                      - generic: Archive
                    - generic [ref=e492]:
                      - button [ref=e493]:
                        - img [ref=e494]
                      - generic: Duplicate
                    - generic [ref=e496]:
                      - button [ref=e497]:
                        - img [ref=e498]
                      - generic: Delete
              - row "E2E Chat WF 1781252878446 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e500] [cursor=pointer]:
                - cell "E2E Chat WF 1781252878446 v1" [ref=e501]:
                  - generic [ref=e502]:
                    - generic [ref=e503]: E2E Chat WF 1781252878446
                    - generic [ref=e504]: v1
                - cell "Published" [ref=e505]:
                  - generic [ref=e506]: Published
                - cell "Web" [ref=e507]:
                  - generic "Web Chat" [ref=e509]:
                    - img [ref=e510]
                    - generic [ref=e513]: Web
                - cell "0" [ref=e514]
                - cell "12/06/2026" [ref=e515]
                - cell "Share Link Archive Duplicate Delete" [ref=e516]:
                  - generic [ref=e517]:
                    - generic [ref=e518]:
                      - button [ref=e519]:
                        - img [ref=e520]
                      - generic: Share Link
                    - button [disabled] [ref=e523]:
                      - img [ref=e524]
                    - button [disabled] [ref=e527]:
                      - img [ref=e528]
                    - generic [ref=e530]:
                      - button [ref=e531]:
                        - img [ref=e532]
                      - generic: Archive
                    - generic [ref=e534]:
                      - button [ref=e535]:
                        - img [ref=e536]
                      - generic: Duplicate
                    - generic [ref=e538]:
                      - button [ref=e539]:
                        - img [ref=e540]
                      - generic: Delete
              - row "E2E Edges 1781252838219 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e542] [cursor=pointer]:
                - cell "E2E Edges 1781252838219" [ref=e543]:
                  - generic [ref=e545]: E2E Edges 1781252838219
                - cell "Draft" [ref=e546]:
                  - generic [ref=e547]: Draft
                - cell "Web" [ref=e548]:
                  - generic "Web Chat" [ref=e550]:
                    - img [ref=e551]
                    - generic [ref=e554]: Web
                - cell "0" [ref=e555]
                - cell "12/06/2026" [ref=e556]
                - cell "Archive Duplicate Delete" [ref=e557]:
                  - generic [ref=e558]:
                    - button [disabled] [ref=e560]:
                      - img [ref=e561]
                    - button [disabled] [ref=e564]:
                      - img [ref=e565]
                    - generic [ref=e567]:
                      - button [ref=e568]:
                        - img [ref=e569]
                      - generic: Archive
                    - generic [ref=e571]:
                      - button [ref=e572]:
                        - img [ref=e573]
                      - generic: Duplicate
                    - generic [ref=e575]:
                      - button [ref=e576]:
                        - img [ref=e577]
                      - generic: Delete
              - row "E2E Chat WF 1781252805619 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e579] [cursor=pointer]:
                - cell "E2E Chat WF 1781252805619 v1" [ref=e580]:
                  - generic [ref=e581]:
                    - generic [ref=e582]: E2E Chat WF 1781252805619
                    - generic [ref=e583]: v1
                - cell "Published" [ref=e584]:
                  - generic [ref=e585]: Published
                - cell "Web" [ref=e586]:
                  - generic "Web Chat" [ref=e588]:
                    - img [ref=e589]
                    - generic [ref=e592]: Web
                - cell "0" [ref=e593]
                - cell "12/06/2026" [ref=e594]
                - cell "Share Link Archive Duplicate Delete" [ref=e595]:
                  - generic [ref=e596]:
                    - generic [ref=e597]:
                      - button [ref=e598]:
                        - img [ref=e599]
                      - generic: Share Link
                    - button [disabled] [ref=e602]:
                      - img [ref=e603]
                    - button [disabled] [ref=e606]:
                      - img [ref=e607]
                    - generic [ref=e609]:
                      - button [ref=e610]:
                        - img [ref=e611]
                      - generic: Archive
                    - generic [ref=e613]:
                      - button [ref=e614]:
                        - img [ref=e615]
                      - generic: Duplicate
                    - generic [ref=e617]:
                      - button [ref=e618]:
                        - img [ref=e619]
                      - generic: Delete
              - row "E2E Save Clears 1781192406019 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e621] [cursor=pointer]:
                - cell "E2E Save Clears 1781192406019" [ref=e622]:
                  - generic [ref=e624]: E2E Save Clears 1781192406019
                - cell "Draft" [ref=e625]:
                  - generic [ref=e626]: Draft
                - cell "Web" [ref=e627]:
                  - generic "Web Chat" [ref=e629]:
                    - img [ref=e630]
                    - generic [ref=e633]: Web
                - cell "0" [ref=e634]
                - cell "11/06/2026" [ref=e635]
                - cell "Archive Duplicate Delete" [ref=e636]:
                  - generic [ref=e637]:
                    - button [disabled] [ref=e639]:
                      - img [ref=e640]
                    - button [disabled] [ref=e643]:
                      - img [ref=e644]
                    - generic [ref=e646]:
                      - button [ref=e647]:
                        - img [ref=e648]
                      - generic: Archive
                    - generic [ref=e650]:
                      - button [ref=e651]:
                        - img [ref=e652]
                      - generic: Duplicate
                    - generic [ref=e654]:
                      - button [ref=e655]:
                        - img [ref=e656]
                      - generic: Delete
              - row "E2E Publish OK 1781192234056 v1 Published Web 2 11/06/2026 Share Link Analytics Executions Archive Duplicate Delete" [ref=e658] [cursor=pointer]:
                - cell "E2E Publish OK 1781192234056 v1" [ref=e659]:
                  - generic [ref=e660]:
                    - generic [ref=e661]: E2E Publish OK 1781192234056
                    - generic [ref=e662]: v1
                - cell "Published" [ref=e663]:
                  - generic [ref=e664]: Published
                - cell "Web" [ref=e665]:
                  - generic "Web Chat" [ref=e667]:
                    - img [ref=e668]
                    - generic [ref=e671]: Web
                - cell "2" [ref=e672]:
                  - button "2" [ref=e673]
                - cell "11/06/2026" [ref=e674]
                - cell "Share Link Analytics Executions Archive Duplicate Delete" [ref=e675]:
                  - generic [ref=e676]:
                    - generic [ref=e677]:
                      - button [ref=e678]:
                        - img [ref=e679]
                      - generic: Share Link
                    - generic [ref=e681]:
                      - button [ref=e682]:
                        - img [ref=e683]
                      - generic: Analytics
                    - generic [ref=e685]:
                      - button [ref=e686]:
                        - img [ref=e687]
                      - generic: Executions
                    - generic [ref=e689]:
                      - button [ref=e690]:
                        - img [ref=e691]
                      - generic: Archive
                    - generic [ref=e693]:
                      - button [ref=e694]:
                        - img [ref=e695]
                      - generic: Duplicate
                    - generic [ref=e697]:
                      - button [ref=e698]:
                        - img [ref=e699]
                      - generic: Delete
              - row "E2E Node Config 1781192183674 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e701] [cursor=pointer]:
                - cell "E2E Node Config 1781192183674" [ref=e702]:
                  - generic [ref=e704]: E2E Node Config 1781192183674
                - cell "Draft" [ref=e705]:
                  - generic [ref=e706]: Draft
                - cell "Web" [ref=e707]:
                  - generic "Web Chat" [ref=e709]:
                    - img [ref=e710]
                    - generic [ref=e713]: Web
                - cell "0" [ref=e714]
                - cell "11/06/2026" [ref=e715]
                - cell "Archive Duplicate Delete" [ref=e716]:
                  - generic [ref=e717]:
                    - button [disabled] [ref=e719]:
                      - img [ref=e720]
                    - button [disabled] [ref=e723]:
                      - img [ref=e724]
                    - generic [ref=e726]:
                      - button [ref=e727]:
                        - img [ref=e728]
                      - generic: Archive
                    - generic [ref=e730]:
                      - button [ref=e731]:
                        - img [ref=e732]
                      - generic: Duplicate
                    - generic [ref=e734]:
                      - button [ref=e735]:
                        - img [ref=e736]
                      - generic: Delete
              - row "E2E Edges 1781192129819 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e738] [cursor=pointer]:
                - cell "E2E Edges 1781192129819" [ref=e739]:
                  - generic [ref=e741]: E2E Edges 1781192129819
                - cell "Draft" [ref=e742]:
                  - generic [ref=e743]: Draft
                - cell "Web" [ref=e744]:
                  - generic "Web Chat" [ref=e746]:
                    - img [ref=e747]
                    - generic [ref=e750]: Web
                - cell "0" [ref=e751]
                - cell "11/06/2026" [ref=e752]
                - cell "Archive Duplicate Delete" [ref=e753]:
                  - generic [ref=e754]:
                    - button [disabled] [ref=e756]:
                      - img [ref=e757]
                    - button [disabled] [ref=e760]:
                      - img [ref=e761]
                    - generic [ref=e763]:
                      - button [ref=e764]:
                        - img [ref=e765]
                      - generic: Archive
                    - generic [ref=e767]:
                      - button [ref=e768]:
                        - img [ref=e769]
                      - generic: Duplicate
                    - generic [ref=e771]:
                      - button [ref=e772]:
                        - img [ref=e773]
                      - generic: Delete
              - row "E2E Save Clears 1781189839698 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e775] [cursor=pointer]:
                - cell "E2E Save Clears 1781189839698" [ref=e776]:
                  - generic [ref=e778]: E2E Save Clears 1781189839698
                - cell "Draft" [ref=e779]:
                  - generic [ref=e780]: Draft
                - cell "Web" [ref=e781]:
                  - generic "Web Chat" [ref=e783]:
                    - img [ref=e784]
                    - generic [ref=e787]: Web
                - cell "0" [ref=e788]
                - cell "11/06/2026" [ref=e789]
                - cell "Archive Duplicate Delete" [ref=e790]:
                  - generic [ref=e791]:
                    - button [disabled] [ref=e793]:
                      - img [ref=e794]
                    - button [disabled] [ref=e797]:
                      - img [ref=e798]
                    - generic [ref=e800]:
                      - button [ref=e801]:
                        - img [ref=e802]
                      - generic: Archive
                    - generic [ref=e804]:
                      - button [ref=e805]:
                        - img [ref=e806]
                      - generic: Duplicate
                    - generic [ref=e808]:
                      - button [ref=e809]:
                        - img [ref=e810]
                      - generic: Delete
              - row "E2E Publish OK 1781189712162 v1 Published Web 3 11/06/2026 Share Link Analytics Executions Archive Duplicate Delete" [ref=e812] [cursor=pointer]:
                - cell "E2E Publish OK 1781189712162 v1" [ref=e813]:
                  - generic [ref=e814]:
                    - generic [ref=e815]: E2E Publish OK 1781189712162
                    - generic [ref=e816]: v1
                - cell "Published" [ref=e817]:
                  - generic [ref=e818]: Published
                - cell "Web" [ref=e819]:
                  - generic "Web Chat" [ref=e821]:
                    - img [ref=e822]
                    - generic [ref=e825]: Web
                - cell "3" [ref=e826]:
                  - button "3" [ref=e827]
                - cell "11/06/2026" [ref=e828]
                - cell "Share Link Analytics Executions Archive Duplicate Delete" [ref=e829]:
                  - generic [ref=e830]:
                    - generic [ref=e831]:
                      - button [ref=e832]:
                        - img [ref=e833]
                      - generic: Share Link
                    - generic [ref=e835]:
                      - button [ref=e836]:
                        - img [ref=e837]
                      - generic: Analytics
                    - generic [ref=e839]:
                      - button [ref=e840]:
                        - img [ref=e841]
                      - generic: Executions
                    - generic [ref=e843]:
                      - button [ref=e844]:
                        - img [ref=e845]
                      - generic: Archive
                    - generic [ref=e847]:
                      - button [ref=e848]:
                        - img [ref=e849]
                      - generic: Duplicate
                    - generic [ref=e851]:
                      - button [ref=e852]:
                        - img [ref=e853]
                      - generic: Delete
              - row "E2E Node Config 1781189662051 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e855] [cursor=pointer]:
                - cell "E2E Node Config 1781189662051" [ref=e856]:
                  - generic [ref=e858]: E2E Node Config 1781189662051
                - cell "Draft" [ref=e859]:
                  - generic [ref=e860]: Draft
                - cell "Web" [ref=e861]:
                  - generic "Web Chat" [ref=e863]:
                    - img [ref=e864]
                    - generic [ref=e867]: Web
                - cell "0" [ref=e868]
                - cell "11/06/2026" [ref=e869]
                - cell "Archive Duplicate Delete" [ref=e870]:
                  - generic [ref=e871]:
                    - button [disabled] [ref=e873]:
                      - img [ref=e874]
                    - button [disabled] [ref=e877]:
                      - img [ref=e878]
                    - generic [ref=e880]:
                      - button [ref=e881]:
                        - img [ref=e882]
                      - generic: Archive
                    - generic [ref=e884]:
                      - button [ref=e885]:
                        - img [ref=e886]
                      - generic: Duplicate
                    - generic [ref=e888]:
                      - button [ref=e889]:
                        - img [ref=e890]
                      - generic: Delete
              - row "E2E Edges 1781189624621 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e892] [cursor=pointer]:
                - cell "E2E Edges 1781189624621" [ref=e893]:
                  - generic [ref=e895]: E2E Edges 1781189624621
                - cell "Draft" [ref=e896]:
                  - generic [ref=e897]: Draft
                - cell "Web" [ref=e898]:
                  - generic "Web Chat" [ref=e900]:
                    - img [ref=e901]
                    - generic [ref=e904]: Web
                - cell "0" [ref=e905]
                - cell "11/06/2026" [ref=e906]
                - cell "Archive Duplicate Delete" [ref=e907]:
                  - generic [ref=e908]:
                    - button [disabled] [ref=e910]:
                      - img [ref=e911]
                    - button [disabled] [ref=e914]:
                      - img [ref=e915]
                    - generic [ref=e917]:
                      - button [ref=e918]:
                        - img [ref=e919]
                      - generic: Archive
                    - generic [ref=e921]:
                      - button [ref=e922]:
                        - img [ref=e923]
                      - generic: Duplicate
                    - generic [ref=e925]:
                      - button [ref=e926]:
                        - img [ref=e927]
                      - generic: Delete
              - row "E2E Chat WF 1781177585002 v1 Published Web 0 11/06/2026 Share Link Archive Duplicate Delete" [ref=e929] [cursor=pointer]:
                - cell "E2E Chat WF 1781177585002 v1" [ref=e930]:
                  - generic [ref=e931]:
                    - generic [ref=e932]: E2E Chat WF 1781177585002
                    - generic [ref=e933]: v1
                - cell "Published" [ref=e934]:
                  - generic [ref=e935]: Published
                - cell "Web" [ref=e936]:
                  - generic "Web Chat" [ref=e938]:
                    - img [ref=e939]
                    - generic [ref=e942]: Web
                - cell "0" [ref=e943]
                - cell "11/06/2026" [ref=e944]
                - cell "Share Link Archive Duplicate Delete" [ref=e945]:
                  - generic [ref=e946]:
                    - generic [ref=e947]:
                      - button [ref=e948]:
                        - img [ref=e949]
                      - generic: Share Link
                    - button [disabled] [ref=e952]:
                      - img [ref=e953]
                    - button [disabled] [ref=e956]:
                      - img [ref=e957]
                    - generic [ref=e959]:
                      - button [ref=e960]:
                        - img [ref=e961]
                      - generic: Archive
                    - generic [ref=e963]:
                      - button [ref=e964]:
                        - img [ref=e965]
                      - generic: Duplicate
                    - generic [ref=e967]:
                      - button [ref=e968]:
                        - img [ref=e969]
                      - generic: Delete
              - row "E2E Chat WF 1781177534501 v1 Published Web 0 11/06/2026 Share Link Archive Duplicate Delete" [ref=e971] [cursor=pointer]:
                - cell "E2E Chat WF 1781177534501 v1" [ref=e972]:
                  - generic [ref=e973]:
                    - generic [ref=e974]: E2E Chat WF 1781177534501
                    - generic [ref=e975]: v1
                - cell "Published" [ref=e976]:
                  - generic [ref=e977]: Published
                - cell "Web" [ref=e978]:
                  - generic "Web Chat" [ref=e980]:
                    - img [ref=e981]
                    - generic [ref=e984]: Web
                - cell "0" [ref=e985]
                - cell "11/06/2026" [ref=e986]
                - cell "Share Link Archive Duplicate Delete" [ref=e987]:
                  - generic [ref=e988]:
                    - generic [ref=e989]:
                      - button [ref=e990]:
                        - img [ref=e991]
                      - generic: Share Link
                    - button [disabled] [ref=e994]:
                      - img [ref=e995]
                    - button [disabled] [ref=e998]:
                      - img [ref=e999]
                    - generic [ref=e1001]:
                      - button [ref=e1002]:
                        - img [ref=e1003]
                      - generic: Archive
                    - generic [ref=e1005]:
                      - button [ref=e1006]:
                        - img [ref=e1007]
                      - generic: Duplicate
                    - generic [ref=e1009]:
                      - button [ref=e1010]:
                        - img [ref=e1011]
                      - generic: Delete
          - generic [ref=e1014]:
            - button "Previous page" [disabled] [ref=e1015]:
              - img [ref=e1016]
            - button "1" [ref=e1018] [cursor=pointer]
            - button "2" [ref=e1019] [cursor=pointer]
            - button "3" [ref=e1020] [cursor=pointer]
            - generic [ref=e1021]: …
            - button "5" [ref=e1022] [cursor=pointer]
            - button "Next page" [ref=e1023] [cursor=pointer]:
              - img [ref=e1024]
```

# Test source

```ts
  1   | const { expect } = require('@playwright/test');
  2   | const BasePage = require('./BasePage');
  3   | const logger = require('../utils/logger');
  4   | 
  5   | class WorkflowsPage extends BasePage {
  6   |   constructor(page) {
  7   |     super(page);
  8   |     this.path = '/admin/workflows';
  9   |     this.urlPattern = /\/admin\/workflows(\/|$|\?)/;
  10  |     this.listResponsePattern = /\/api\/v\d+\/admin\/workflows(\?|$)/;
  11  | 
  12  |     // Sidebar — matches test-card hint: `nav a:has-text("Workflows")`
  13  |     this.sidebarLink = page.getByRole('link', { name: /^workflows$/i }).first();
  14  | 
  15  |     // List view top-bar
  16  |     this.heading = page.getByRole('heading', { name: /^workflows$/i });
  17  |     this.newWorkflowButton = page.getByRole('button', { name: /^new workflow$/i });
  18  |     this.searchInput = page.getByPlaceholder(/^search workflows/i);
  19  | 
  20  |     // Create / builder form fields
  21  |     this.workflowNameInput = page.getByPlaceholder(/^workflow name$/i);
  22  | 
  23  |     // List table
  24  |     this.tableRows = page.locator('table tbody tr');
  25  |     this.columnHeaders = {
  26  |       name: page.getByRole('columnheader', { name: /^name$/i }),
  27  |       status: page.getByRole('columnheader', { name: /^status$/i }),
  28  |       channel: page.getByRole('columnheader', { name: /^channel$/i }),
  29  |       executions: page.getByRole('columnheader', { name: /^executions$/i }),
  30  |       created: page.getByRole('columnheader', { name: /^created$/i }),
  31  |       actions: page.getByRole('columnheader', { name: /^actions$/i }),
  32  |     };
  33  | 
  34  |     // Duplicate opens an in-app modal (a plain fixed-overlay <div>, NOT a
  35  |     // role="dialog" element) titled "Duplicate Workflow" with a "Duplicate"
  36  |     // confirm button. The row's duplicate icon button has no accessible name,
  37  |     // so an exact "Duplicate" button name resolves uniquely to the modal.
  38  |     this.confirmDuplicateButton = page.getByRole('button', { name: /^duplicate$/i });
  39  |     // The "Unsaved changes" prompt shows a "Leave" action button. Keep the
  40  |     // locator simple — any visible Leave button on screen is the one to click.
  41  |     this.unsavedLeaveButton = page.getByRole('button', { name: /^leave$/i });
  42  | 
  43  |     // Builder controls (visible only when the builder view is rendered)
  44  |     this.builderSaveButton = page.getByRole('button', { name: /^save$/i });
  45  |     this.backToWorkflowsButton = page.getByRole('button', { name: /^back to workflows$/i });
  46  |   }
  47  | 
  48  |   rowByName(name) {
  49  |     return this.tableRows.filter({ hasText: name }).first();
  50  |   }
  51  | 
  52  |   // Row action icons are anonymous <button> elements (no aria-label/title), but
  53  |   // each is wrapped in a `.group/btn` div that also renders a hover tooltip
  54  |   // containing the action label ("Duplicate", "Delete", …). Scoping to that
  55  |   // wrapper by its label text is robust against draft-vs-published rows (the
  56  |   // Share-Link icon and executions-count button only render in some states),
  57  |   // unlike positional indexing.
  58  |   rowActionButton(name, label) {
  59  |     return this.rowByName(name)
  60  |       .locator('.group\\/btn')
  61  |       .filter({ hasText: new RegExp(`^${label}$`, 'i') })
  62  |       .getByRole('button');
  63  |   }
  64  | 
  65  |   rowDuplicateButton(name) {
  66  |     return this.rowActionButton(name, 'Duplicate');
  67  |   }
  68  | 
  69  |   rowDeleteButton(name) {
  70  |     return this.rowActionButton(name, 'Delete');
  71  |   }
  72  | 
  73  |   async openFromSidebar() {
  74  |     logger.info('Click sidebar Workflows link');
  75  |     await this.sidebarLink.click();
  76  |     await this.page.waitForURL(this.urlPattern, { timeout: 30_000 });
> 77  |     await this.page.waitForLoadState('networkidle');
      |                     ^ TimeoutError: page.waitForLoadState: Timeout 30000ms exceeded.
  78  |   }
  79  | 
  80  |   // Ensures the list view is rendered. If the builder is currently open
  81  |   // (regardless of how we got here), exits via "Back to workflows" and
  82  |   // discards any unsaved edits by clicking Leave when the prompt appears.
  83  |   async ensureOnList() {
  84  |     if (await this.columnHeaders.name.isVisible()) {
  85  |       return;
  86  |     }
  87  |     logger.info('Builder is open — clicking "Back to workflows"');
  88  |     await this.backToWorkflowsButton.click();
  89  |     // After Back to workflows, the Unsaved-changes prompt usually appears.
  90  |     // Wait briefly for either the prompt or the list to render, then click
  91  |     // Leave if the prompt is up.
  92  |     await this.unsavedLeaveButton
  93  |       .or(this.columnHeaders.name)
  94  |       .first()
  95  |       .waitFor({ state: 'visible', timeout: 15_000 });
  96  |     if (await this.unsavedLeaveButton.isVisible()) {
  97  |       logger.info('Discarding unsaved edits via Leave');
  98  |       await this.unsavedLeaveButton.click();
  99  |     }
  100 |     await this.columnHeaders.name.waitFor({ state: 'visible', timeout: 30_000 });
  101 |     await this.page.waitForLoadState('networkidle');
  102 |   }
  103 | 
  104 |   async verifyListLoaded() {
  105 |     await expect(this.page).toHaveURL(this.urlPattern);
  106 |     await expect(this.heading).toBeVisible();
  107 |     await expect(this.columnHeaders.name).toBeVisible();
  108 |     await expect(this.columnHeaders.status).toBeVisible();
  109 |     await expect(this.columnHeaders.created).toBeVisible();
  110 |     await expect(this.columnHeaders.actions).toBeVisible();
  111 |   }
  112 | 
  113 |   async clickNewWorkflow() {
  114 |     logger.info('Click "New workflow" button');
  115 |     await this.newWorkflowButton.click();
  116 |     await this.workflowNameInput.waitFor({ state: 'visible', timeout: 30_000 });
  117 |   }
  118 | 
  119 |   async fillWorkflowName(name) {
  120 |     await this.workflowNameInput.fill(name);
  121 |   }
  122 | 
  123 |   async saveWorkflow() {
  124 |     logger.info('Click Save in builder');
  125 |     await this.builderSaveButton.click();
  126 |     await this.page.waitForLoadState('networkidle');
  127 |   }
  128 | 
  129 |   async search(query) {
  130 |     logger.info(`Search workflows for "${query}"`);
  131 |     await this.searchInput.fill(query);
  132 |   }
  133 | 
  134 |   async getVisibleRowCount() {
  135 |     return this.tableRows.count();
  136 |   }
  137 | 
  138 |   // Clicks the row's Duplicate icon, waits for the confirm modal, then confirms.
  139 |   // The modal pre-fills the name as "Copy of <name>"; we keep that default.
  140 |   async duplicateAfterSearch(name) {
  141 |     logger.info(`Click Duplicate icon for "${name}" and confirm in modal`);
  142 |     await this.rowDuplicateButton(name).click();
  143 |     await this.confirmDuplicateButton.waitFor({ state: 'visible', timeout: 10_000 });
  144 |     await this.confirmDuplicateButton.click();
  145 |   }
  146 | 
  147 |   // Clicks the row's Delete icon and accepts the native browser confirm dialog.
  148 |   // Registers a one-time `dialog` listener that auto-accepts; the captured
  149 |   // Dialog is returned via a promise that resolves when the listener fires.
  150 |   async deleteAfterSearchAcceptingDialog(name) {
  151 |     logger.info(`Click Delete icon for "${name}" and accept native browser dialog`);
  152 |     let resolveDialog;
  153 |     const dialogReady = new Promise((resolve) => {
  154 |       resolveDialog = resolve;
  155 |     });
  156 |     this.page.once('dialog', async (dialog) => {
  157 |       resolveDialog(dialog);
  158 |       await dialog.accept();
  159 |     });
  160 |     await this.rowDeleteButton(name).click();
  161 |     return dialogReady;
  162 |   }
  163 | 
  164 |   async duplicateWorkflow(name) {
  165 |     logger.info(`Duplicate workflow "${name}"`);
  166 |     await this.rowDuplicateButton(name).click();
  167 |     await this.confirmDuplicateButton.waitFor({ state: 'visible', timeout: 10_000 });
  168 |     await this.confirmDuplicateButton.click();
  169 |   }
  170 | }
  171 | 
  172 | module.exports = WorkflowsPage;
  173 | 
```
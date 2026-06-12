# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: smoke/Workflow/publish.spec.js >> @smoke Workflows - Publish lifecycle >> @P0 WF_230 - Publish valid workflow
- Location: tests/smoke/Workflow/publish.spec.js:54:3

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
      - link "Tickets 97" [ref=e18] [cursor=pointer]:
        - /url: /admin/dashboard?tab=tickets
        - img [ref=e19]
        - generic [ref=e21]: Tickets
        - generic [ref=e22]: "97"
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
              - row "E2E Chat WF 1781259688909 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e226] [cursor=pointer]:
                - cell "E2E Chat WF 1781259688909 v1" [ref=e227]:
                  - generic [ref=e228]:
                    - generic [ref=e229]: E2E Chat WF 1781259688909
                    - generic [ref=e230]: v1
                - cell "Published" [ref=e231]:
                  - generic [ref=e232]: Published
                - cell "Web" [ref=e233]:
                  - generic "Web Chat" [ref=e235]:
                    - img [ref=e236]
                    - generic [ref=e239]: Web
                - cell "0" [ref=e240]
                - cell "12/06/2026" [ref=e241]
                - cell "Share Link Archive Duplicate Delete" [ref=e242]:
                  - generic [ref=e243]:
                    - generic [ref=e244]:
                      - button [ref=e245]:
                        - img [ref=e246]
                      - generic: Share Link
                    - button [disabled] [ref=e249]:
                      - img [ref=e250]
                    - button [disabled] [ref=e253]:
                      - img [ref=e254]
                    - generic [ref=e256]:
                      - button [ref=e257]:
                        - img [ref=e258]
                      - generic: Archive
                    - generic [ref=e260]:
                      - button [ref=e261]:
                        - img [ref=e262]
                      - generic: Duplicate
                    - generic [ref=e264]:
                      - button [ref=e265]:
                        - img [ref=e266]
                      - generic: Delete
              - row "E2E Edges 1781259628822 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e268] [cursor=pointer]:
                - cell "E2E Edges 1781259628822" [ref=e269]:
                  - generic [ref=e271]: E2E Edges 1781259628822
                - cell "Draft" [ref=e272]:
                  - generic [ref=e273]: Draft
                - cell "Web" [ref=e274]:
                  - generic "Web Chat" [ref=e276]:
                    - img [ref=e277]
                    - generic [ref=e280]: Web
                - cell "0" [ref=e281]
                - cell "12/06/2026" [ref=e282]
                - cell "Archive Duplicate Delete" [ref=e283]:
                  - generic [ref=e284]:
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
              - row "E2E Chat WF 1781259611374 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e305] [cursor=pointer]:
                - cell "E2E Chat WF 1781259611374 v1" [ref=e306]:
                  - generic [ref=e307]:
                    - generic [ref=e308]: E2E Chat WF 1781259611374
                    - generic [ref=e309]: v1
                - cell "Published" [ref=e310]:
                  - generic [ref=e311]: Published
                - cell "Web" [ref=e312]:
                  - generic "Web Chat" [ref=e314]:
                    - img [ref=e315]
                    - generic [ref=e318]: Web
                - cell "0" [ref=e319]
                - cell "12/06/2026" [ref=e320]
                - cell "Share Link Archive Duplicate Delete" [ref=e321]:
                  - generic [ref=e322]:
                    - generic [ref=e323]:
                      - button [ref=e324]:
                        - img [ref=e325]
                      - generic: Share Link
                    - button [disabled] [ref=e328]:
                      - img [ref=e329]
                    - button [disabled] [ref=e332]:
                      - img [ref=e333]
                    - generic [ref=e335]:
                      - button [ref=e336]:
                        - img [ref=e337]
                      - generic: Archive
                    - generic [ref=e339]:
                      - button [ref=e340]:
                        - img [ref=e341]
                      - generic: Duplicate
                    - generic [ref=e343]:
                      - button [ref=e344]:
                        - img [ref=e345]
                      - generic: Delete
              - row "E2E Save Clears 1781253414025 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e347] [cursor=pointer]:
                - cell "E2E Save Clears 1781253414025" [ref=e348]:
                  - generic [ref=e350]: E2E Save Clears 1781253414025
                - cell "Draft" [ref=e351]:
                  - generic [ref=e352]: Draft
                - cell "Web" [ref=e353]:
                  - generic "Web Chat" [ref=e355]:
                    - img [ref=e356]
                    - generic [ref=e359]: Web
                - cell "0" [ref=e360]
                - cell "12/06/2026" [ref=e361]
                - cell "Archive Duplicate Delete" [ref=e362]:
                  - generic [ref=e363]:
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
              - row "E2E Node Config 1781252967759 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e384] [cursor=pointer]:
                - cell "E2E Node Config 1781252967759" [ref=e385]:
                  - generic [ref=e387]: E2E Node Config 1781252967759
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
              - row "E2E Chat WF 1781252957696 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e421] [cursor=pointer]:
                - cell "E2E Chat WF 1781252957696 v1" [ref=e422]:
                  - generic [ref=e423]:
                    - generic [ref=e424]: E2E Chat WF 1781252957696
                    - generic [ref=e425]: v1
                - cell "Published" [ref=e426]:
                  - generic [ref=e427]: Published
                - cell "Web" [ref=e428]:
                  - generic "Web Chat" [ref=e430]:
                    - img [ref=e431]
                    - generic [ref=e434]: Web
                - cell "0" [ref=e435]
                - cell "12/06/2026" [ref=e436]
                - cell "Share Link Archive Duplicate Delete" [ref=e437]:
                  - generic [ref=e438]:
                    - generic [ref=e439]:
                      - button [ref=e440]:
                        - img [ref=e441]
                      - generic: Share Link
                    - button [disabled] [ref=e444]:
                      - img [ref=e445]
                    - button [disabled] [ref=e448]:
                      - img [ref=e449]
                    - generic [ref=e451]:
                      - button [ref=e452]:
                        - img [ref=e453]
                      - generic: Archive
                    - generic [ref=e455]:
                      - button [ref=e456]:
                        - img [ref=e457]
                      - generic: Duplicate
                    - generic [ref=e459]:
                      - button [ref=e460]:
                        - img [ref=e461]
                      - generic: Delete
              - row "E2E Chat WF 1781252878446 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e463] [cursor=pointer]:
                - cell "E2E Chat WF 1781252878446 v1" [ref=e464]:
                  - generic [ref=e465]:
                    - generic [ref=e466]: E2E Chat WF 1781252878446
                    - generic [ref=e467]: v1
                - cell "Published" [ref=e468]:
                  - generic [ref=e469]: Published
                - cell "Web" [ref=e470]:
                  - generic "Web Chat" [ref=e472]:
                    - img [ref=e473]
                    - generic [ref=e476]: Web
                - cell "0" [ref=e477]
                - cell "12/06/2026" [ref=e478]
                - cell "Share Link Archive Duplicate Delete" [ref=e479]:
                  - generic [ref=e480]:
                    - generic [ref=e481]:
                      - button [ref=e482]:
                        - img [ref=e483]
                      - generic: Share Link
                    - button [disabled] [ref=e486]:
                      - img [ref=e487]
                    - button [disabled] [ref=e490]:
                      - img [ref=e491]
                    - generic [ref=e493]:
                      - button [ref=e494]:
                        - img [ref=e495]
                      - generic: Archive
                    - generic [ref=e497]:
                      - button [ref=e498]:
                        - img [ref=e499]
                      - generic: Duplicate
                    - generic [ref=e501]:
                      - button [ref=e502]:
                        - img [ref=e503]
                      - generic: Delete
              - row "E2E Edges 1781252838219 Draft Web 0 12/06/2026 Archive Duplicate Delete" [ref=e505] [cursor=pointer]:
                - cell "E2E Edges 1781252838219" [ref=e506]:
                  - generic [ref=e508]: E2E Edges 1781252838219
                - cell "Draft" [ref=e509]:
                  - generic [ref=e510]: Draft
                - cell "Web" [ref=e511]:
                  - generic "Web Chat" [ref=e513]:
                    - img [ref=e514]
                    - generic [ref=e517]: Web
                - cell "0" [ref=e518]
                - cell "12/06/2026" [ref=e519]
                - cell "Archive Duplicate Delete" [ref=e520]:
                  - generic [ref=e521]:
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
              - row "E2E Chat WF 1781252805619 v1 Published Web 0 12/06/2026 Share Link Archive Duplicate Delete" [ref=e542] [cursor=pointer]:
                - cell "E2E Chat WF 1781252805619 v1" [ref=e543]:
                  - generic [ref=e544]:
                    - generic [ref=e545]: E2E Chat WF 1781252805619
                    - generic [ref=e546]: v1
                - cell "Published" [ref=e547]:
                  - generic [ref=e548]: Published
                - cell "Web" [ref=e549]:
                  - generic "Web Chat" [ref=e551]:
                    - img [ref=e552]
                    - generic [ref=e555]: Web
                - cell "0" [ref=e556]
                - cell "12/06/2026" [ref=e557]
                - cell "Share Link Archive Duplicate Delete" [ref=e558]:
                  - generic [ref=e559]:
                    - generic [ref=e560]:
                      - button [ref=e561]:
                        - img [ref=e562]
                      - generic: Share Link
                    - button [disabled] [ref=e565]:
                      - img [ref=e566]
                    - button [disabled] [ref=e569]:
                      - img [ref=e570]
                    - generic [ref=e572]:
                      - button [ref=e573]:
                        - img [ref=e574]
                      - generic: Archive
                    - generic [ref=e576]:
                      - button [ref=e577]:
                        - img [ref=e578]
                      - generic: Duplicate
                    - generic [ref=e580]:
                      - button [ref=e581]:
                        - img [ref=e582]
                      - generic: Delete
              - row "E2E Save Clears 1781192406019 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e584] [cursor=pointer]:
                - cell "E2E Save Clears 1781192406019" [ref=e585]:
                  - generic [ref=e587]: E2E Save Clears 1781192406019
                - cell "Draft" [ref=e588]:
                  - generic [ref=e589]: Draft
                - cell "Web" [ref=e590]:
                  - generic "Web Chat" [ref=e592]:
                    - img [ref=e593]
                    - generic [ref=e596]: Web
                - cell "0" [ref=e597]
                - cell "11/06/2026" [ref=e598]
                - cell "Archive Duplicate Delete" [ref=e599]:
                  - generic [ref=e600]:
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
              - row "E2E Publish OK 1781192234056 v1 Published Web 2 11/06/2026 Share Link Analytics Executions Archive Duplicate Delete" [ref=e621] [cursor=pointer]:
                - cell "E2E Publish OK 1781192234056 v1" [ref=e622]:
                  - generic [ref=e623]:
                    - generic [ref=e624]: E2E Publish OK 1781192234056
                    - generic [ref=e625]: v1
                - cell "Published" [ref=e626]:
                  - generic [ref=e627]: Published
                - cell "Web" [ref=e628]:
                  - generic "Web Chat" [ref=e630]:
                    - img [ref=e631]
                    - generic [ref=e634]: Web
                - cell "2" [ref=e635]:
                  - button "2" [ref=e636]
                - cell "11/06/2026" [ref=e637]
                - cell "Share Link Analytics Executions Archive Duplicate Delete" [ref=e638]:
                  - generic [ref=e639]:
                    - generic [ref=e640]:
                      - button [ref=e641]:
                        - img [ref=e642]
                      - generic: Share Link
                    - generic [ref=e644]:
                      - button [ref=e645]:
                        - img [ref=e646]
                      - generic: Analytics
                    - generic [ref=e648]:
                      - button [ref=e649]:
                        - img [ref=e650]
                      - generic: Executions
                    - generic [ref=e652]:
                      - button [ref=e653]:
                        - img [ref=e654]
                      - generic: Archive
                    - generic [ref=e656]:
                      - button [ref=e657]:
                        - img [ref=e658]
                      - generic: Duplicate
                    - generic [ref=e660]:
                      - button [ref=e661]:
                        - img [ref=e662]
                      - generic: Delete
              - row "E2E Node Config 1781192183674 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e664] [cursor=pointer]:
                - cell "E2E Node Config 1781192183674" [ref=e665]:
                  - generic [ref=e667]: E2E Node Config 1781192183674
                - cell "Draft" [ref=e668]:
                  - generic [ref=e669]: Draft
                - cell "Web" [ref=e670]:
                  - generic "Web Chat" [ref=e672]:
                    - img [ref=e673]
                    - generic [ref=e676]: Web
                - cell "0" [ref=e677]
                - cell "11/06/2026" [ref=e678]
                - cell "Archive Duplicate Delete" [ref=e679]:
                  - generic [ref=e680]:
                    - button [disabled] [ref=e682]:
                      - img [ref=e683]
                    - button [disabled] [ref=e686]:
                      - img [ref=e687]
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
              - row "E2E Edges 1781192129819 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e701] [cursor=pointer]:
                - cell "E2E Edges 1781192129819" [ref=e702]:
                  - generic [ref=e704]: E2E Edges 1781192129819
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
              - row "E2E Save Clears 1781189839698 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e738] [cursor=pointer]:
                - cell "E2E Save Clears 1781189839698" [ref=e739]:
                  - generic [ref=e741]: E2E Save Clears 1781189839698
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
              - row "E2E Publish OK 1781189712162 v1 Published Web 3 11/06/2026 Share Link Analytics Executions Archive Duplicate Delete" [ref=e775] [cursor=pointer]:
                - cell "E2E Publish OK 1781189712162 v1" [ref=e776]:
                  - generic [ref=e777]:
                    - generic [ref=e778]: E2E Publish OK 1781189712162
                    - generic [ref=e779]: v1
                - cell "Published" [ref=e780]:
                  - generic [ref=e781]: Published
                - cell "Web" [ref=e782]:
                  - generic "Web Chat" [ref=e784]:
                    - img [ref=e785]
                    - generic [ref=e788]: Web
                - cell "3" [ref=e789]:
                  - button "3" [ref=e790]
                - cell "11/06/2026" [ref=e791]
                - cell "Share Link Analytics Executions Archive Duplicate Delete" [ref=e792]:
                  - generic [ref=e793]:
                    - generic [ref=e794]:
                      - button [ref=e795]:
                        - img [ref=e796]
                      - generic: Share Link
                    - generic [ref=e798]:
                      - button [ref=e799]:
                        - img [ref=e800]
                      - generic: Analytics
                    - generic [ref=e802]:
                      - button [ref=e803]:
                        - img [ref=e804]
                      - generic: Executions
                    - generic [ref=e806]:
                      - button [ref=e807]:
                        - img [ref=e808]
                      - generic: Archive
                    - generic [ref=e810]:
                      - button [ref=e811]:
                        - img [ref=e812]
                      - generic: Duplicate
                    - generic [ref=e814]:
                      - button [ref=e815]:
                        - img [ref=e816]
                      - generic: Delete
              - row "E2E Node Config 1781189662051 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e818] [cursor=pointer]:
                - cell "E2E Node Config 1781189662051" [ref=e819]:
                  - generic [ref=e821]: E2E Node Config 1781189662051
                - cell "Draft" [ref=e822]:
                  - generic [ref=e823]: Draft
                - cell "Web" [ref=e824]:
                  - generic "Web Chat" [ref=e826]:
                    - img [ref=e827]
                    - generic [ref=e830]: Web
                - cell "0" [ref=e831]
                - cell "11/06/2026" [ref=e832]
                - cell "Archive Duplicate Delete" [ref=e833]:
                  - generic [ref=e834]:
                    - button [disabled] [ref=e836]:
                      - img [ref=e837]
                    - button [disabled] [ref=e840]:
                      - img [ref=e841]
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
              - row "E2E Edges 1781189624621 Draft Web 0 11/06/2026 Archive Duplicate Delete" [ref=e855] [cursor=pointer]:
                - cell "E2E Edges 1781189624621" [ref=e856]:
                  - generic [ref=e858]: E2E Edges 1781189624621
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
              - row "E2E Chat WF 1781177585002 v1 Published Web 0 11/06/2026 Share Link Archive Duplicate Delete" [ref=e892] [cursor=pointer]:
                - cell "E2E Chat WF 1781177585002 v1" [ref=e893]:
                  - generic [ref=e894]:
                    - generic [ref=e895]: E2E Chat WF 1781177585002
                    - generic [ref=e896]: v1
                - cell "Published" [ref=e897]:
                  - generic [ref=e898]: Published
                - cell "Web" [ref=e899]:
                  - generic "Web Chat" [ref=e901]:
                    - img [ref=e902]
                    - generic [ref=e905]: Web
                - cell "0" [ref=e906]
                - cell "11/06/2026" [ref=e907]
                - cell "Share Link Archive Duplicate Delete" [ref=e908]:
                  - generic [ref=e909]:
                    - generic [ref=e910]:
                      - button [ref=e911]:
                        - img [ref=e912]
                      - generic: Share Link
                    - button [disabled] [ref=e915]:
                      - img [ref=e916]
                    - button [disabled] [ref=e919]:
                      - img [ref=e920]
                    - generic [ref=e922]:
                      - button [ref=e923]:
                        - img [ref=e924]
                      - generic: Archive
                    - generic [ref=e926]:
                      - button [ref=e927]:
                        - img [ref=e928]
                      - generic: Duplicate
                    - generic [ref=e930]:
                      - button [ref=e931]:
                        - img [ref=e932]
                      - generic: Delete
              - row "E2E Chat WF 1781177534501 v1 Published Web 0 11/06/2026 Share Link Archive Duplicate Delete" [ref=e934] [cursor=pointer]:
                - cell "E2E Chat WF 1781177534501 v1" [ref=e935]:
                  - generic [ref=e936]:
                    - generic [ref=e937]: E2E Chat WF 1781177534501
                    - generic [ref=e938]: v1
                - cell "Published" [ref=e939]:
                  - generic [ref=e940]: Published
                - cell "Web" [ref=e941]:
                  - generic "Web Chat" [ref=e943]:
                    - img [ref=e944]
                    - generic [ref=e947]: Web
                - cell "0" [ref=e948]
                - cell "11/06/2026" [ref=e949]
                - cell "Share Link Archive Duplicate Delete" [ref=e950]:
                  - generic [ref=e951]:
                    - generic [ref=e952]:
                      - button [ref=e953]:
                        - img [ref=e954]
                      - generic: Share Link
                    - button [disabled] [ref=e957]:
                      - img [ref=e958]
                    - button [disabled] [ref=e961]:
                      - img [ref=e962]
                    - generic [ref=e964]:
                      - button [ref=e965]:
                        - img [ref=e966]
                      - generic: Archive
                    - generic [ref=e968]:
                      - button [ref=e969]:
                        - img [ref=e970]
                      - generic: Duplicate
                    - generic [ref=e972]:
                      - button [ref=e973]:
                        - img [ref=e974]
                      - generic: Delete
              - row "E2E Chat WF 1781174572211 v1 Published Web 0 11/06/2026 Share Link Archive Duplicate Delete" [ref=e976] [cursor=pointer]:
                - cell "E2E Chat WF 1781174572211 v1" [ref=e977]:
                  - generic [ref=e978]:
                    - generic [ref=e979]: E2E Chat WF 1781174572211
                    - generic [ref=e980]: v1
                - cell "Published" [ref=e981]:
                  - generic [ref=e982]: Published
                - cell "Web" [ref=e983]:
                  - generic "Web Chat" [ref=e985]:
                    - img [ref=e986]
                    - generic [ref=e989]: Web
                - cell "0" [ref=e990]
                - cell "11/06/2026" [ref=e991]
                - cell "Share Link Archive Duplicate Delete" [ref=e992]:
                  - generic [ref=e993]:
                    - generic [ref=e994]:
                      - button [ref=e995]:
                        - img [ref=e996]
                      - generic: Share Link
                    - button [disabled] [ref=e999]:
                      - img [ref=e1000]
                    - button [disabled] [ref=e1003]:
                      - img [ref=e1004]
                    - generic [ref=e1006]:
                      - button [ref=e1007]:
                        - img [ref=e1008]
                      - generic: Archive
                    - generic [ref=e1010]:
                      - button [ref=e1011]:
                        - img [ref=e1012]
                      - generic: Duplicate
                    - generic [ref=e1014]:
                      - button [ref=e1015]:
                        - img [ref=e1016]
                      - generic: Delete
          - generic [ref=e1019]:
            - button "Previous page" [disabled] [ref=e1020]:
              - img [ref=e1021]
            - button "1" [ref=e1023] [cursor=pointer]
            - button "2" [ref=e1024] [cursor=pointer]
            - button "3" [ref=e1025] [cursor=pointer]
            - button "4" [ref=e1026] [cursor=pointer]
            - button "Next page" [ref=e1027] [cursor=pointer]:
              - img [ref=e1028]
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
**Chart automation \- handover**

### **Simplified Workflow (Phased and Action-Oriented)**

#### Pre-Test

1. **Determine Feasibility:**  
   * Analytics evaluates the vertical's suitability for chart automation.  
2. **Define Audiences:**  
   * Analytics and Biz Dev decide on audiences and provide a file to Ops (e.g: [Payroll](https://docs.google.com/spreadsheets/d/1hIzU_osD6Q6x8HkLefxCM0Br7slXeGzT_i_yawUC8p8/edit?gid=0#gid=0)).  
3. **Create Audiences and Tests:**  
   * BPM assigns tasks on Monday and notifies the product of them.  
   * Ops create audiences, product list variants, and tests.  
4. **Verify Sorting:**  
   * Analytics and Biz Dev validate chart automation sorting.  
   * Escalate sorting issues to ML if needed.

   **5\. Adjust Model Configuration:**

   * Product? updates configurations to 50% High Risk, 50% Medium Risk.

#### Test

1. **Initial Review:**  
   * Analytics checks performance after two days, focusing on clickshare.  
   * Add the vertical to anodot alert (bizdev should connect with anadot champion on his industry)  
2. **Ongoing Review:**  
   * Analytics and Biz Dev conduct weekly/bi-weekly performance reviews.  
   * Ensure performance differences are not caused by noise (check the differences in the sorting).  
3. **Escalation:**  
   * Analytics connects with ML for unresolved issues.

#### 

#### Implementation

1. **Finalize Rules:**  
   * Ops convert tests into rules or set default product list variants.  
2. **Adjust Model Configuration:**  
   * Product? updates configurations to 40% High Risk, 40% Medium Risk, and 20% Default.  
     * Allocate 100% High Risk if a budget mechanism is enabled.

#### Ongoing

1. **Create or split Audiences:**  
   * Follow Pre-Test steps but replace tests with rules.  
   * Biz Dev specifies changes and ensures audience uniqueness.  
2. **Monitor and Analyze:**  
   * Biz Dev tracks performance.  
   * Analytics assists with detailed analysis and escalates complex issues to ML.

### **Guides:**

1. #### Step-by-step guide for operation (xbox \+ salesforce) \- [https://naturalintelligence.atlassian.net/wiki/spaces/XBP/pages/1208156166/Chart+automation+-+Step+by+step+guide+operation](https://naturalintelligence.atlassian.net/wiki/spaces/XBP/pages/1208156166/Chart+automation+-+Step+by+step+guide+operation)

2. #### Analytics (FAQ & essential reports) \- [https://naturalintelligence.atlassian.net/wiki/spaces/XBP/pages/1134723189/Chart+Automation+-+Analytics](https://naturalintelligence.atlassian.net/wiki/spaces/XBP/pages/1134723189/Chart+Automation+-+Analytics)

3. #### Chart automation overview \- [Chat automation - industries](https://docs.google.com/presentation/d/10V52T7jt5bHP6nMRvPvw5gaYUrAvBB7D1uAS-p6khYE/edit?usp=sharing)

   [Chart Automation Overview For Industries 2025](https://docs.google.com/presentation/d/1WZ4bdK3VE1vaKuEwN5opyuJ_1XrOleZufgTwPB2buBg/edit#slide=id.g34da53c80b3_0_8)  
   1. Record: [Ron / Max : Automation for Meals Delivery  (2024-06-27 11:39 GMT+3)](https://drive.google.com/file/d/1tWWNmdn2Wya8kTtHsSbThLX5pH0ppm4L/view?usp=sharing)

### **Important information:**

#### Model Configuration

Model configuration is sensitive and offers three options based on the scenario:

1. **40% High Risk, 40% Medium Risk, 20% Default:** Standard configuration.  
2. **50% High Risk, 50% Medium Risk:** Used during testing or implementation without a budget.  
3. **100% High Risk:** Applicable during implementation with a budget.

#### Budget

1. **Budget Constraints:** The budget considers changes from the past 1-2 days, but it cannot predict future **manual** changes.  
2. **Max Budget:** This is the absolute limit and not a target to reach.  
3. **Budget Gaps:** Ensure a minimum gap of at least 10% between the max and min values to avoid instability (the minimum is optional).  
4. **Position Constraints:** Biz Dev should leverage position constraints to prevent unwanted changes, such as disabling low positions for high-quality audiences.  
5. **Manual factoring** \- can ask from ML to factoring the predicted visits.  
6. [Budget Presentation](https://docs.google.com/presentation/d/1VCS09j-DGLOacGHXfpNJcNHxZ6qtbH-n7IBBcTd6Rdc/edit#slide=id.g1e6fc8d2463_0_0)

#### Exploration [Exploration](https://docs.google.com/document/d/16XdmwGrW20T9eDKqKEysO1-WExTPdN5sjpXw7p9yyz0/edit?tab=t.0#heading=h.3x29xy669nl4) (Unreleased Feature)

Exploration provides suggestions based on EPC that differ from the current order. This aims to:

1. Highlight opportunities missed by the chart.  
2. Allow Biz Dev to test these opportunities and generate more data to improve the chart's learning.

**Challenges:**

* **Adoption:** Requires Biz Dev to actively use it.  
* **Configuration and Monitoring:** Needs careful setup of model configuration percentages and position constraints to prevent overrides.

### **Future plans:**

#### Xbox:

1. Ideal \- One place to manage the product lists (all the types), without the rules and test.  
   1.  Ensure users can view the automation sorting before going live.  
2. Create automatic tests & rules from the audience page- [Automatic Tests from Audiences](https://docs.google.com/document/d/10S4KDwqRJS3fd-CCBpWK99-H8VOJHTiEns_-Y3p9Tmw/edit?usp=sharing) can be the first phase.

#### Algorithm:

1. **Expanded Personalization:** Optimize beyond the audience level by analyzing and combining similar audiences to improve personalization further.


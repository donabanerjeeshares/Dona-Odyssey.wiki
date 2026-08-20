
# **AI Driven Network Observability Platform**

A case study describing how I designed and built an autonomous, AI powered network observability system that reduces MTTR, improves reliability, and transforms outage management through Generative AI, Copilot assistance, and Agentic automation.

## **1. Product Strategy and Vision**

### **Vision**  
I defined the vision to build an intelligent and autonomous network observability platform that reduces outage resolution time, improves reliability, and empowers operations teams with AI driven insights and automated remediation.

### **Value Proposition**  
The solution eliminates manual triage, accelerates RCA creation, reduces dependency on human expertise, and enables faster recovery through autonomous actions.  
Key outcomes include:  
- Reduced MTTR and MTTD  
- Enterprise wide operational efficiency through autonomous workflows  
- Real time customer communication without manual drafting  

### **Success Metrics**  
I measured success through MTTR reduction, number of incidents autonomously resolved, Copilot adoption rate, RCA accuracy, and reduction in escalations.

---

## **2. Problem Discovery and Customer Understanding**

### **Customer Pain Points**  
Teams struggled with noisy alerts, slow triage, lack of unified visibility, and delayed remediation due to human bottlenecks.

### **User Personas**  
I focused on IT engineers, SREs, service owners who needed fast insights, and customers and vendors who depended on timely communication.

### **Incident Workflow**  
The existing workflow involved a customer raising an issue, SREs performing manual log review, cross team coordination, hypothesis testing, remediation execution, and slow communication drafting. This validated the need for automation.

---

## **3. AI Architecture and Layering**

I used a real incident from Maersk where a Texas FC WAN link failure caused Nike orders to fail.

### **Generative AI**  
Generative AI scanned logs, routing errors, API failures, and packet loss. It answered what failed, where it failed, and what the logs indicated.  
**Outcome:** Identified that the Texas WAN link dropped, causing Nike booking failures.

### **AI Copilot**  
Copilot provided human in the loop assistance. It interpreted the blast radius, identified impacted services and customers, suggested the quickest remediation, and outlined next steps.

### **Agentic AI**  
Agentic AI validated the outage, checked backup availability, and determined whether failover could be triggered. It executed actions autonomously through predefined workflows.

---

## **4. End to End Workflow Integration**

### **Unified Output**  
I designed the system so all three layers produce a single incident card containing the AI summary, Copilot recommendations, and Agentic AI actions.

### **Data Flow**  
Logs and telemetry flowed into the AI engine.  
Generative AI interpreted them.  
Copilot contextualized them.  
Agentic AI acted on them.

---

## **Decision Logic**

### **Rule Based Triggers**  
- Packet loss above eighty percent triggered diagnostics  
- Nike booking failures above five attempts flagged an outage  

### **Confidence Scoring**  
The system validated incidents by checking log failure counts, error consistency, and historical patterns.  
- High confidence → initiate automated workflow  
- Low confidence → wait for human intervention  

### **Dependency Mapping**  
Nike booking depended on the Texas WAN link.  
The WAN link depended on the MPLS link.  
Failover could impact inventory and shipment label services.  
I used this mapping to prevent unintended consequences.

### **Safety Check**  
I ensured reversibility, compliance, and approval requirements before any autonomous action.

---

## **Execution Flow**

Did a rule trigger fire  
        ↓  
Is the incident real  
        ↓  
Will the action impact other systems  
        ↓  
Is it safe to act  
        ↓  
If yes the system remediates automatically  
If no it waits or requests human approval  

---

## **Technical Details**

- Linux based cloud containers  
- Nvidia processors  
- Webhook connectivity  
- Langchain framework  
- Open source GPT  
- Generative AI, conversation AI, automation AI  

The model ran entirely in the cloud because network observability required large scale inference and centralized processing.

---

## **5. Risk, Safety and Governance**

### **Failure Modes**  
False positives, incorrect remediation, dependency misinterpretation, and automation loops.

### **Mitigation**  
I added guardrails, human approval modes, and rollback workflows.

### **Human Override**  
Humans intervened when confidence was low or remediation was high risk.

### **Auditability**  
Every AI insight, recommendation, and action was logged with timestamps, reasoning, and verification steps.

---

## **6. Execution, Roadmap and Prioritization**

### **MVP Definition**  
I defined the MVP as anomaly detection, RCA generation, Copilot assistance, and safe mode autonomous remediation.

### **Prioritization**  
RCA generation → Copilot assistance → safe mode automation → full agentic workflows.

### **Cross Functional Alignment**  
I aligned network engineering, AI and ML teams, SREs, and product stakeholders through shared KPIs, incident simulations, and iterative rollout.

---

## **7. Scenario Based Example: Texas FC Outage**

### **Incident Walkthrough**  
The AI stack detected the WAN link drop, explained Nike booking failures, guided the outage team, and autonomously rerouted traffic to restore service.

### **Layer Interaction**  
Generative AI explained the outage.  
Copilot interpreted impact and suggested remediation.  
Agentic AI executed the fix.

### **Front End Aggregation**  
The dashboard displayed a unified incident card containing the summary, recommendations, and autonomous actions.

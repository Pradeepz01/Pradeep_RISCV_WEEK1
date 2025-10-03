# Week-1: Verilog Simulation & Yosys Exploration 🖥️

This week focuses on writing, simulating, and synthesizing Verilog designs.  

---

<details>
<summary>📅 Day 1</summary>

- Simulated a **Verilog file** using **Icarus Verilog (iverilog)**.  
- Analyzed the simulation outputs as waveforms in **GTKWave**.  
- Learned to edit and view code efficiently in **Vim text editor**.  

<p align="center">
  <img width="809" height="425" alt="day1" src="https://github.com/user-attachments/assets/db3816f1-2f04-45c6-88c7-03dd31227d02" />
</p>

<p align="center">
  <img width="1201" height="764" alt="gtkwaveandVim" src="https://github.com/user-attachments/assets/6ec811d0-256a-41c4-b9f6-a5b8475e80f4" />
</p>

---

### 🔧 Yosys Work

- Successfully created a **netlist** using Yosys.  
- Exported the netlist as a **PDF** instead of the default `.dot` format for easier viewing.  

<p align="center">
  <img width="1228" height="482" alt="yosys-pdf" src="https://github.com/user-attachments/assets/9ceb9645-0774-4c49-834a-ce3ba09adaec" />
</p>

<p align="center">
  <img width="1220" height="146" alt="yosys-terminal" src="https://github.com/user-attachments/assets/d444a6a7-7411-43b6-a452-20f2da1085e6" />
</p>
</details>
---
<details>
<summary>📅 Day 2</summary>

- Learned about the **Liberty (.lib) file properties**:  
  - `025C` → Operating temperature  
  - `1V80` → Supply voltage  

<p align="center">
  <img width="433" height="88" alt="day2-liberty" src="https://github.com/user-attachments/assets/f9c56a38-134a-46c7-a294-ac9f2a78c072" />
</p>
-We can see the the name of this cell represents that the cell has 5 inputs and first two inputs are "ANDed" and ORed with other 3 inputs.
<p align="center">
  <img width="658" height="220" alt="Screenshot from 2025-09-27 18-31-54" src="https://github.com/user-attachments/assets/6adcec8f-9228-4f7a-8b27-493b5f80920b" />
</p>
-Hierarchical vs Flat Synthesis

<p align="center">
<img width="1076" height="365" alt="image" src="https://github.com/user-attachments/assets/7ff714ab-8426-48af-b293-2c67b73fd9bf" />

</p>
Without flattening the verilog files looks like this
<p align="center">
<img width="1208" height="766" alt="image" src="https://github.com/user-attachments/assets/83851734-39e3-4294-8e20-bbd57d3c155b" />

</p>

This is how we flatten the synthesis
<p align="center">
<img width="1208" height="766" alt="image" src="https://github.com/user-attachments/assets/63f432a1-05e4-4d9a-8ff6-2d374eaf90f0" />
</p>
-Various flop coding styles
Graphical Representation of reset strategies
<p align="center">
<img width="939" height="250" alt="image" src="https://github.com/user-attachments/assets/a3e0050c-6b30-4237-bac9-d19b4dae3384" />
</p>
<p align="center">
<img width="939" height="250" alt="image" src="https://github.com/user-attachments/assets/98e1a471-4ad7-40e0-b62b-48732db0f93c" />
</p>


</details>
---
</details>

<details>
<summary>📅 Day 3 </summary>

### 🔹 Introduction
On Day 3, I explored **logic optimization techniques** in digital circuits.  
Optimization is important because it reduces **area, power, and delay**.  

There are two main categories:  
- **Combinational logic optimization** → works on logic gates and equations.  
- **Sequential logic optimization** → works on flip-flops and registers.

---

### 🔹 Combinational Logic Optimization
We used Yosys to understand how RTL can be simplified. The main optimization passes were:
- `opt` → performs general optimization.
- `opt_clean -purge` → removes unused wires, gates, and cells.
- Note: Use opt commands before abc-liberty 

**Examples:**
1. **opt_check.v** → reduced to a simple **AND gate**.
    In this this is a complex mux logic module but lets see what happens after synthesizing it using opt and opt_clean -purge
   <p align="center">
   <img width="469" height="107" alt="image" src="https://github.com/user-attachments/assets/c9373cfc-2321-454c-b008-b10b3c2f19fd" />
   </p>
   Now it became an AND gate this is due to the optimization of logic using Yosys opt
   <p align="center">
   <img width="1271" height="349" alt="image" src="https://github.com/user-attachments/assets/209e896d-e858-419c-bc12-625bf0ab171a" />
   </p>
 
2. **multiple_module_opt.v** → showed optimization across **multiple interconnected modules**.
   <p align="center">
   <img width="1280" height="432" alt="image" src="https://github.com/user-attachments/assets/ca82cabd-c736-4f8c-8c09-fd5104ea6495" />
   </p>
   <p align="center">
   <img width="1271" height="569" alt="image" src="https://github.com/user-attachments/assets/b97a237f-f45c-428e-85e4-ffbfea640f4b" />
   </p>

📌 **Key Learning:** 
Complex Verilog code can collapse into just a few gates after synthesis.  
Constant propagation and Boolean simplification play a huge role here.

---

### 🔹 Sequential Logic Optimization
Next, we studied optimization in designs containing **D flip-flops** (DFFs).  
Important concept: **Sequential constant propagation**.

**Examples:**
- **dff_const1.v** → behaved like a normal DFF.
   <p align="center">
  <img width="772" height="433" alt="image" src="https://github.com/user-attachments/assets/98c518c1-6cb4-4f0d-af16-a7bacd65d856" />
  <img width="1248" height="685" alt="image" src="https://github.com/user-attachments/assets/711777ee-7f50-40d0-ab69-0cc305ca87a2" />
   </p>
- **dff_const2.v** → output tied to constant → flop optimized away.
  <p align="center">
  <img width="1270" height="303" alt="image" src="https://github.com/user-attachments/assets/5dab2960-5686-4713-be68-0905bcb5b88f" />
  <img width="1261" height="453" alt="image" src="https://github.com/user-attachments/assets/be46630d-3a7b-4d29-9613-6608b312e22b" />
  </p>
  Here we can see the system optimized it as a wire as the output is tied to a constant. 
- **dff_const5.v** → needed two DFFs, so no further optimization possible.
  <p align="center">
  <img width="1273" height="403" alt="image" src="https://github.com/user-attachments/assets/f75829e6-1a47-4f80-a9cb-5921caa5e0b7" />
  <img width="968" height="543" alt="image" src="https://github.com/user-attachments/assets/eb8b892a-89fe-409b-b151-c9d72a3ef6c2" />
  <img width="1096" height="384" alt="image" src="https://github.com/user-attachments/assets/c1b05748-4295-474f-8b21-792b275cf58b" />
  </p>
  - From the module, it is clearly seen that the design can't be optimized.
  - when the reset is applied, both the outputs `q1` and `q` becomes 0. 
  - If reset is 0 , both the outputs `q1` and `q` becomes 1.
  - So we need 2 flip flops to store the output

📌 **Key Learning:**  
When DFF inputs are constant or outputs unused, synthesis tools remove them to save area and power.

---

### 🔹 Unused Output Optimization
We also studied how **unused outputs** are optimized away.  

**Example: counter_opt.v**
- **Case 1**: Only the LSB (`q[0]`) was used → synthesized to just **1 flip-flop and an inverter**.
  <p align="center">
  <img width="657" height="432" alt="image" src="https://github.com/user-attachments/assets/81afd91a-6517-4b65-91c5-27b66b7dc4b4" />
  <img width="890" height="618" alt="image" src="https://github.com/user-attachments/assets/a777b09d-e51f-4795-8517-2cb4dc27d240" />
  </p>
  - Here the need for 3 flip flops is reduced into 1 flop and an inverter.
  - so the unused outputs is optimized.
 
- **Case 2**: All bits of the counter used → no optimization possible.
  <p align="center">
  <img width="708" height="253" alt="image" src="https://github.com/user-attachments/assets/95fc35e8-6104-4203-ad89-400257172b57" />
  <img width="582" height="491" alt="image" src="https://github.com/user-attachments/assets/2044de1c-37ef-4470-b705-a1e8076091d9" />
  <img width="1273" height="614" alt="image" src="https://github.com/user-attachments/assets/e99c3398-5137-4c26-b01b-8637f83253d5" />
  </p>
  - Unused output optimization only occurs when certain outputs are redundant or unconnected.  
  - Tools retain all flip-flops if all outputs are functional and necessary.

📌 **Key Learning:**  
If certain outputs are never used, the synthesizer will remove the corresponding logic.

---

### ✅ Overall Takeaways
- **Combinational optimization** → constant propagation, Boolean simplification.  
- **Sequential optimization** → flop removal, retiming, and unused output elimination.  
- **Practical result:** RTL may look big, but synthesis reduces it into a **minimal, efficient circuit**.  

This day built a strong foundation for understanding how tools like **Yosys** automatically optimize RTL before mapping to standard cells.
</details>


📂 More days  will be added here as progress continues.

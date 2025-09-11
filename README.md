# TrackMyAssets – Asset Management Portal  

## 📌 Introduction  
TrackMyAssets is a custom ServiceNow application that simplifies and automates asset management. It enables organizations to track IT and non-IT assets, manage ownership, monitor maintenance schedules, and generate reports for better decision-making.  

## 🚩 Problem Statement  
Manual tracking of assets such as laptops, desktops, printers, and monitors often leads to errors, inefficiencies, and missed maintenance schedules. This project provides a ServiceNow-based solution to automate asset tracking, ownership management, and maintenance.  

## 🎯 Objectives  
- Build a scoped ServiceNow application for asset management.  
- Define structured tables to capture asset details.  
- Implement dependent choice fields (Asset Type → Asset Model).  
- Add UI Actions for servicing and retiring assets.  
- Configure Scheduled Jobs for warranty and expiry tracking.  
- Generate reports for analysis and monitoring.  

## 🛠️ Tools & Technologies  
- ServiceNow Studio (Scoped App Development)  
- Update Sets  
- Scheduled Jobs  
- Reports & Dashboards  
- GitHub (Version Control)  

## 📂 Project Modules  
1. **Asset Details Module** – Asset type, model, condition, status, and cost.  
2. **Ownership Module** – Owner email, department, reason, and location.  
3. **Maintenance Module** – Purchase/expiry dates, vendor details, service history.  
4. **Reporting Module** – Assets by type, vendor, department, and expiry status.  

## ⚙️ Implementation Steps  
1. Create a scoped application in **ServiceNow Studio**.  
2. Define the **Assets Track Table** with fields for asset info, ownership, and maintenance.  
3. Configure the **List Layout** with key columns (Asset Number, Serial Number, Status, Assigned To, etc.).  
4. Add **UI Actions** (Mark as Serviced, Mark as Retired).  
5. Configure a **Scheduled Job** for warranty expiry reminders.  
6. Generate **Reports** (Assets by Vendor, Department, Expiring Soon).  
7. Validate with sample records and test workflows.  

## 📊 Reports  
- Assets by Vendor (Donut Chart)  
- Assets by Department (Bar Chart)  
- Assets Expiring Soon (Bar Chart)  

## ✅ Testing & Validation  
- Added sample records (10–20).  
- Verified UI Actions (Serviced/Retired).  
- Ran scheduled jobs to update asset statuses.  
- Checked dependent choice fields and reports.  

## 🌍 Real-World Applications  
- IT companies tracking employee laptops/desktops.  
- Schools/universities managing lab equipment.  
- Hospitals maintaining medical devices.  
- Retail organizations tracking store-level IT and POS devices.  

## 🚀 Future Enhancements  
- Add Service Catalog items for asset requests.  
- Integrate with CMDB for enterprise-wide tracking.  
- Advanced dashboards with KPIs.  
- Approval workflows for asset assignments.  

## 📸 Screenshots  
Refer to the attached document **“TrackMyAssets Doc and Screenshots.pdf”** for step-by-step implementation visuals.  

## 🏁 Conclusion  
TrackMyAssets provides a complete solution for organizational asset management, leveraging ServiceNow capabilities like UI Actions, Scheduled Jobs, and Reporting. It demonstrates practical development skills and is suitable for showcasing as part of a ServiceNow portfolio.  

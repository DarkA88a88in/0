**Cursor**

Perfect! Let me give you a comprehensive guide to study the **Staff Assignment** and **Service Management** parts of the project. I'll show you the main Java files and how they're connected.


# 📚 **Study Guide: Staff Assignment & Service Management**

## 🎯 **1. STAFF ASSIGNMENT SYSTEM**

### **Main Java Files to Study:**

#### **A. Model (Entity)**
```
📁 src/main/java/com/autofuellanka/systemmanager/model/
├── StaffServiceAssignment.java          ← MAIN ENTITY
├── User.java                           ← Staff members
└── ServiceType.java                    ← Services to assign
```

#### **B. Controller (API Endpoints)**
```
📁 src/main/java/com/autofuellanka/systemmanager/controller/
├── StaffServiceAssignmentController.java  ← MAIN CONTROLLER
├── UserController.java                   ← Staff management
└── ServiceTypeController.java            ← Service management
```

#### **C. Repository (Database)**
```
📁 src/main/java/com/autofuellanka/systemmanager/repository/
├── StaffServiceAssignmentRepository.java ← MAIN REPOSITORY
├── UserRepository.java                   ← Staff queries
└── ServiceTypeRepository.java            ← Service queries
```

### **How Staff Assignment Works:**

1. **StaffServiceAssignment.java** - The main entity that connects:
   - `User staff` (which staff member)
   - `ServiceType serviceType` (which service)
   - `String notes` (assignment notes)
   - `LocalDateTime assignedAt` (when assigned)

2. **StaffServiceAssignmentController.java** - Handles:
   - `GET /api/staff-service-assignments` - List all assignments
   - `POST /api/staff-service-assignments` - Create new assignment
   - `PUT /api/staff-service-assignments/{id}` - Update assignment (notes only)
   - `DELETE /api/staff-service-assignments/{id}` - Delete assignment

3. **StaffServiceAssignmentRepository.java** - Database queries:
   - `findByStaff()` - Get assignments for specific staff
   - `findByServiceType()` - Get assignments for specific service
   - `findByStaffAndServiceType()` - Check if assignment exists

---

## 🎯 **2. SERVICE MANAGEMENT SYSTEM**

### **Main Java Files to Study:**

#### **A. Model (Entity)**
```
📁 src/main/java/com/autofuellanka/systemmanager/model/
├── ServiceType.java                     ← MAIN ENTITY
├── Service.java                         ← Individual services
└── Booking.java                         ← Service bookings
```

#### **B. Controller (API Endpoints)**
```
📁 src/main/java/com/autofuellanka/systemmanager/controller/
├── ServiceTypeController.java           ← MAIN CONTROLLER
├── ServiceController.java               ← Service operations
└── BookingController.java               ← Service bookings
```

#### **C. Repository (Database)**
```
📁 src/main/java/com/autofuellanka/systemmanager/repository/
├── ServiceTypeRepository.java           ← MAIN REPOSITORY
├── ServiceRepository.java               ← Service queries
└── BookingRepository.java               ← Booking queries
```

### **How Service Management Works:**

1. **ServiceType.java** - Defines service categories:
   - `String name` (e.g., "Oil Change", "Tire Rotation")
   - `String code` (e.g., "OIL001", "TIRE001")
   - `BigDecimal price` (service cost)
   - `String description` (service details)

2. **ServiceTypeController.java** - Handles:
   - `GET /api/service-types` - List all service types
   - `POST /api/service-types` - Create new service type
   - `PUT /api/service-types/{id}` - Update service type
   - `DELETE /api/service-types/{id}` - Delete service type

---

## 🔗 **3. HOW THEY'RE CONNECTED**

### **Connection Flow:**
```
ServiceType (Oil Change) 
    ↓
StaffServiceAssignment (John assigned to Oil Change)
    ↓
Booking (Customer books Oil Change with John)
    ↓
Service (Actual service performed)
```

### **Key Relationships:**

1. **ServiceType** → **StaffServiceAssignment**
   - One service type can have multiple staff assignments
   - `@ManyToOne` relationship in StaffServiceAssignment

2. **User (Staff)** → **StaffServiceAssignment**
   - One staff member can be assigned to multiple services
   - `@ManyToOne` relationship in StaffServiceAssignment

3. **StaffServiceAssignment** → **Booking**
   - Bookings reference which staff is assigned to which service
   - Used to determine who should perform the service

---

## 📋 **4. STUDY ORDER (Recommended)**

### **Start Here:**
1. **ServiceType.java** - Understand what services are available
2. **ServiceTypeController.java** - See how services are managed
3. **ServiceTypeRepository.java** - Database operations for services

### **Then Study:**
4. **StaffServiceAssignment.java** - The bridge between staff and services
5. **StaffServiceAssignmentController.java** - How assignments are managed
6. **StaffServiceAssignmentRepository.java** - Assignment database queries

### **Finally:**
7. **User.java** - Staff member details
8. **Booking.java** - How customers book services
9. **Frontend components** - How it all looks to users

---

## 🎯 **5. KEY CONCEPTS TO UNDERSTAND**

### **Staff Assignment:**
- **Purpose**: Assign staff members to specific service types
- **Business Logic**: Staff can only perform services they're assigned to
- **CRUD Operations**: Create, Read, Update (notes only), Delete assignments

### **Service Management:**
- **Purpose**: Define what services the business offers
- **Business Logic**: Each service has a price, code, and description
- **CRUD Operations**: Full CRUD for service types

### **Integration:**
- **Booking System**: Uses assignments to determine available staff
- **Scheduling**: Staff assignments affect who can be booked
- **Reporting**: Track which staff perform which services

---

## 📁 **6. FRONTEND CONNECTIONS**

### **Staff Assignment Frontend:**
```
📁 frontend/src/components/staff/
└── StaffServiceAssignments.jsx          ← Main UI component
```

### **Service Management Frontend:**
```
📁 frontend/src/components/staff/
└── ServiceTypes.jsx                     ← Main UI component
```

### **How Frontend Connects to Backend:**
- Frontend calls API endpoints from controllers
- Uses `fetch()` to communicate with Java backend
- Displays data from database through API responses

---

## 🚀 **7. QUICK START STUDY PLAN**

### **Day 1: Service Management**
1. Read `ServiceType.java` - Understand the data structure
2. Read `ServiceTypeController.java` - See API endpoints
3. Test API endpoints using Postman or browser

### **Day 2: Staff Assignment**
1. Read `StaffServiceAssignment.java` - Understand relationships
2. Read `StaffServiceAssignmentController.java` - See assignment logic
3. Understand how staff and services are connected

### **Day 3: Integration**
1. See how bookings use assignments
2. Understand the complete flow from service creation to staff assignment to booking
3. Study the frontend components

This should give you a complete understanding of how these systems work together! 🎓


```plaintext
📁 src/main/java/com/autofuellanka/systemmanager/model/
├── StaffServiceAssignment.java          ← MAIN ENTITY
├── User.java                           ← Staff members
└── ServiceType.java                    ← Services to assign
```

```plaintext
📁 src/main/java/com/autofuellanka/systemmanager/controller/
├── StaffServiceAssignmentController.java  ← MAIN CONTROLLER
├── UserController.java                   ← Staff management
└── ServiceTypeController.java            ← Service management
```

```plaintext
📁 src/main/java/com/autofuellanka/systemmanager/repository/
├── StaffServiceAssignmentRepository.java ← MAIN REPOSITORY
├── UserRepository.java                   ← Staff queries
└── ServiceTypeRepository.java            ← Service queries
```

```plaintext
📁 src/main/java/com/autofuellanka/systemmanager/model/
├── ServiceType.java                     ← MAIN ENTITY
├── Service.java                         ← Individual services
└── Booking.java                         ← Service bookings
```

```plaintext
📁 src/main/java/com/autofuellanka/systemmanager/controller/
├── ServiceTypeController.java           ← MAIN CONTROLLER
├── ServiceController.java               ← Service operations
└── BookingController.java               ← Service bookings
```

```plaintext
📁 src/main/java/com/autofuellanka/systemmanager/repository/
├── ServiceTypeRepository.java           ← MAIN REPOSITORY
├── ServiceRepository.java               ← Service queries
└── BookingRepository.java               ← Booking queries
```

```plaintext
ServiceType (Oil Change) 
    ↓
StaffServiceAssignment (John assigned to Oil Change)
    ↓
Booking (Customer books Oil Change with John)
    ↓
Service (Actual service performed)
```

```plaintext
📁 frontend/src/components/staff/
└── StaffServiceAssignments.jsx          ← Main UI component
```

```plaintext
📁 frontend/src/components/staff/
└── ServiceTypes.jsx                     ← Main UI component
```
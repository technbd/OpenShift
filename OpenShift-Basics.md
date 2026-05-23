## OpenShift:

OpenShift একটি অত্যাধুনিক কনটেইনার প্ল্যাটফর্ম যা ডেভেলপার এবং কোম্পানিগুলিকে অ্যাপ্লিকেশন তৈরি, পরিচালনা এবং স্কেল করার জন্য শক্তিশালী সরঞ্জাম প্রদান করে। এর জন্য সঠিক হার্ডওয়্যার, সফটওয়্যার, এবং  প্রাসঙ্গিক দক্ষতার প্রয়োজন। OpenShift শেখা এবং ব্যবহারের মাধ্যমে আধুনিক সফটওয়্যার উন্নয়নে দক্ষতা অর্জন করা যায়, যা বর্তমান প্রযুক্তিগত বিশ্বের জন্য অপরিহার্য।

Kubernetes এবং OpenShift উভয়ই কন্টেইনার অর্কেস্ট্রেশন প্ল্যাটফর্ম, তবে তাদের মধ্যে কিছু মৌলিক পার্থক্য এবং সম্পর্ক রয়েছে। OpenShift মূলত Kubernetes-এর উপর ভিত্তি করে তৈরি করা একটি এন্টারপ্রাইজ-লেভেল প্ল্যাটফর্ম, যা Kubernetes-এর উপর আরও অতিরিক্ত ফিচার এবং টুলস সংযুক্ত করে একটি উন্নত এবং ব্যবহারযোগ্য প্যাকেজে রূপান্তরিত করেছে। 


### Kubernetes vs OpenShift: 

_নিচে Kubernetes এবং OpenShift-এর সম্পর্ক এবং তাদের মধ্যে পার্থক্য ব্যাখ্যা করা হলো:_

1. Kubernetes: সংক্ষিপ্ত বিবরণ: 
Kubernetes হলো একটি ওপেন-সোর্স কন্টেইনার অর্কেস্ট্রেশন প্ল্যাটফর্ম যা কন্টেইনারাইজড অ্যাপ্লিকেশনগুলো ডেপ্লয়, ম্যানেজ, এবং স্কেল করতে ব্যবহৃত হয়। এটি কন্টেইনারগুলোকে গ্রুপ করে এবং ক্লাস্টারের রিসোর্সগুলো  অপটিমাইজ করে, যাতে অ্যাপ্লিকেশনগুলো সহজে এবং দক্ষভাবে পরিচালিত হয়। Kubernetes কন্টেইনার ডেপ্লয়মেন্ট, স্কেলিং, এবং ম্যানেজমেন্টের স্বয়ংক্রিয় ব্যবস্থা প্রদান করে, যা বিভিন্ন প্ল্যাটফর্মে কাজ করতে সক্ষম।

2. OpenShift: সংক্ষিপ্ত বিবরণ: 
OpenShift হলো Red Hat দ্বারা তৈরি করা একটি Kubernetes-বেসড প্ল্যাটফর্ম যা একটি সম্পূর্ণ PaaS (Platform-as-a-Service) সমাধান হিসেবে কাজ করে। এটি Kubernetes-এর উপর আরও বেশ কিছু ফিচার, টুলস, এবং সিকিউরিটি ব্যবস্থাপনা সংযুক্ত করে ব্যবহারকারীদের একটি উন্নত এবং ব্যবহারযোগ্য অভিজ্ঞতা দেয়। OpenShift মূলত Kubernetes-কে ভিত্তি করে তৈরি, তবে এটি Kubernetes-এর সমস্ত ফিচারই সরবরাহ করে এবং অতিরিক্ত কিছু ইনগ্রেশন এবং কনফিগারেশন অপশন যোগ করে।

_Kubernetes এবং OpenShift-এর সম্পর্ক এবং পার্থক্য:_
| বৈশিষ্ট্য | Kubernetes | OpenShift | 
| ----- | ---------- | --------- | 
| ভিত্তি  |  ওপেন-সোর্স কন্টেইনার অর্কেস্ট্রেশন প্ল্যাটফর্ম  |  Kubernetes-based Enterprise Platform-এর উপর ভিত্তি করে তৈরি একটি PaaS সলিউশন| 
| ইনস্টলেশন এবং সেটআপ | ম্যানুয়ালি ইনস্টল এবং কনফিগারেশন করতে হয় | ইনস্টলেশন সহজতর এবং প্রায়-ইনস্ট্যান্ট সিস্টেম কনফিগারেশন প্রদান করে | 
| সিকিউরিটি | Kubernetes-এ সিকিউরিটি কনফিগারেশন এবং পলিসি ম্যানুয়ালি করতে হয় | OpenShift এন্ড-টু-এন্ড সিকিউরিটি প্রদান করে, যার মধ্যে বিল্ট-ইন রোল-বেসড অ্যাক্সেস কন্ট্রোল (RBAC) এবং নেটওয়ার্ক পলিসি আছে |
| ইন্টিগ্রেশন | Kubernetes-এ অন্যান্য টুলস এবং সিস্টেম ম্যানুয়ালি ইন্টিগ্রেট করতে হয়  |  OpenShift ডিফল্টভাবে CI/CD, সোর্স-টু-ইমেজ (S2I), এবং অন্যান্য ডেভেলপমেন্ট টুলসের ইন্টিগ্রেশন প্রদান করে | 
| ডেভেলপমেন্ট ফ্লো | সাধারণত Docker এবং Kubernetes কনফিগারেশন ম্যানুয়ালি করতে হয়  | OpenShift নিজস্ব DevOps টুলস এবং সোর্স-কোড ইন্টিগ্রেশন সহজ করে, যা ডেভেলপমেন্ট ফ্লোকে দ্রুত করে তোলে | 
| ব্যবহার | ফ্লেক্সিবল কিন্তু কমপ্লেক্স। ডেভেলপার এবং অপারেশন টিম নিজেদের মতো করে কনফিগার করতে পারে | এন্টারপ্রাইজ-লেভেল ব্যবহারের জন্য প্রস্তুত, একটি ইন্টিগ্রেটেড এবং কনফিগারড সিস্টেম সরবরাহ করে | 


### OpenShift এর মূল বৈশিষ্ট্য:

- **Kubernetes ভিত্তিক প্ল্যাটফর্ম**: OpenShift Kubernetes-এর উপরে তৈরি, যা কনটেইনার অর্কেস্ট্রেশন এবং ব্যবস্থাপনা সহজ করে।
- **ডেভেলপমেন্ট টুলস**: অটোমেটেড CI/CD pipeline, স্কেলিং, এবং ডেপ্লয়মেন্টের জন্য সমন্বিত টুলস।
- **Multi-tenancy support**: একাধিক প্রকল্প এবং ব্যবহারকারীকে আলাদা পরিবেশে কাজ করার সুবিধা।
- **অ্যাক্সেস কন্ট্রোল**: নিরাপত্তা এবং অ্যাক্সেস নিয়ন্ত্রণের জন্য উন্নত ব্যবস্থা।
- **ডেভেলপার ফ্রেন্ডলি**: ব্যবহারকারী-বান্ধব ইন্টারফেস এবং ডকুমেন্টেশন।




## OpenShift-এর আর্কিটেকচারের প্রধান স্তরগুলো:

OpenShift-এর আর্কিটেকচার মূলত Kubernetes-এর আর্কিটেকচারের উপরে তৈরি হলেও এতে বেশ কিছু অতিরিক্ত কম্পোনেন্ট এবং সেবার সমন্বয় রয়েছে। 



```
----------------------------------------------
Application Layer 
- Pods, Deployments, Routes, Services
----------------------------------------------
OpenShift Services Layer
- OpenShift Router, Image Registry, Build System (S2I), Monitoring 
----------------------------------------------
Kubernetes Core Layer 
- API Server, Controller Manager, Scheduler, Etcd 
----------------------------------------------
Infrastructure Layer
- Master Node, Worker Node, Virtual Machines, Physical Machines 
----------------------------------------------
```

নিচে OpenShift-এর আর্কিটেকচারের বিভিন্ন স্তর এবং কম্পোনেন্ট ব্যাখ্যা করা হলো:


### 1. Infrastructure Layer: 
এই স্তরে Physical / Virtual / Cloud environment-এ মেশিনগুলোতে OpenShift ইনস্টল করা হয়। এটি ক্লাউড, অন-প্রিমাইস, বা ভার্চুয়ালাইজড পরিবেশে স্থাপন করা যেতে পারে।

OpenShift ক্লাস্টারের নোডগুলো ফিজিক্যাল বা ভার্চুয়াল মেশিন হতে পারে এবং দুই ধরনের নোড থাকে:
- **Master Node**: এটি ক্লাস্টারের কন্ট্রোল প্লেন পরিচালনা করে এবং Kubernetes API, কন্ট্রোলার, এবং স্কেজুলার পরিচালনা করে।
- **Worker Node**: এখানে অ্যাপ্লিকেশন পডগুলো রান করে এবং Kubernetes-এর মাধ্যমে পরিচালিত হয়।


### 2. Kubernetes Core Layer: 
এই স্তরে Kubernetes-এর মূল কম্পোনেন্টগুলো অন্তর্ভুক্ত থাকে যা OpenShift-এর মূল ভিত্তি হিসেবে কাজ করে। OpenShift-এর কন্ট্রোল প্লেন এবং Kubernetes API সার্ভারসহ বেশ কিছু গুরুত্বপূর্ণ কম্পোনেন্ট এই স্তরে থাকে।

- **API Server**: Kubernetes-এর API সার্ভার ক্লাস্টারের মূল কন্ট্রোল পয়েন্ট হিসেবে কাজ করে। এটি API রিকোয়েস্ট গ্রহণ করে এবং ক্লাস্টার ম্যানেজমেন্টের জন্য নির্দেশ দেয়।
- **Controller Manager**: এটি ক্লাস্টারের বিভিন্ন রিসোর্স ম্যানেজ করে, যেমন ডিপ্লয়মেন্ট, পড স্কেলিং, এবং স্টোরেজ।
- **Scheduler**: এটি ক্লাস্টারের ওয়ার্কার নোডে পডগুলোর ডিপ্লয়মেন্ট এবং তাদের অ্যাসাইনমেন্ট পরিচালনা করে।
- **Etcd**: এটি একটি কন্ট্রোল প্লেন ডেটাবেস হিসেবে কাজ করে, যেখানে ক্লাস্টারের কনফিগারেশন এবং স্টেট সংরক্ষিত থাকে।


### 3. OpenShift Services Layer: 
এই স্তরে OpenShift-এর অতিরিক্ত সেবা এবং ফিচার রয়েছে যা Kubernetes-এর ওপর অতিরিক্ত কার্যক্ষমতা এবং ইউজার-ফ্রেন্ডলি ইন্টারফেস প্রদান করে।

- **OpenShift Router**: এটি একটি লোড-ব্যালান্সার হিসেবে কাজ করে, যা ট্র্যাফিক পরিচালনা করে এবং অ্যাপ্লিকেশন পডের মধ্যে যোগাযোগ স্থাপন করে।
- **Image Registry**: OpenShift একটি বিল্ট-ইন ইমেজ রেজিস্ট্রি প্রদান করে, যেখানে ডেভেলপাররা তাদের কন্টেইনার ইমেজ আপলোড, সংরক্ষণ এবং পুনরায় ব্যবহার করতে পারে।
- **Build System (S2I)**: OpenShift একটি সোর্স-টু-ইমেজ (S2I) সিস্টেম সরবরাহ করে, যা সোর্স কোড থেকে সরাসরি কন্টেইনার ইমেজ তৈরি করতে সক্ষম।
- **Monitoring and Logging**: OpenShift ক্লাস্টারের মনিটরিং এবং লগিং সুবিধা প্রদান করে, যা Prometheus এবং EFK (Elasticsearch, Fluentd, Kibana) স্ট্যাকের মাধ্যমে পরিচালিত হয়।


### 4. Application Layer: 
এই স্তরে ব্যবহারকারীদের অ্যাপ্লিকেশন এবং ওয়ার্কলোড ডেপ্লয় করা হয়। এটি Kubernetes পড, ডিপ্লয়মেন্ট, সার্ভিস, এবং রুটিংয়ের মাধ্যমে পরিচালিত হয়।

- **Pods**: এটি অ্যাপ্লিকেশনের একক ইউনিট, যেখানে একটি বা একাধিক কন্টেইনার চলতে পারে।
- **Deployments**: OpenShift ডিপ্লয়মেন্ট, রিপ্লিকা সেট, এবং ডেমনসেট ম্যানেজ করতে Kubernetes-এর উপর ভিত্তি করে কাজ করে।
- **Routes and Services**: OpenShift অ্যাপ্লিকেশনগুলোর জন্য রাউট এবং সার্ভিস তৈরি করে, যা বিভিন্ন পড এবং সার্ভিসের মধ্যে যোগাযোগ স্থাপন করে।




### OpenShift আর্কিটেকচারের বৈশিষ্ট্য:
- **Multi-cloud and On-premises Support**: OpenShift বিভিন্ন ক্লাউড প্রোভাইডার (AWS, Azure, GCP) এবং অন-প্রিমাইস পরিবেশে ইন্সটল এবং ব্যবহারের জন্য উপযুক্ত।
- **Enterprise-grade security**: উচ্চমানের সিকিউরিটি, অ্যাক্সেস কন্ট্রোল, কমপ্লায়েন্স, মনিটরিং এবং ঝুঁকি ব্যবস্থাপনা প্রদান করে।
- **Built-in automation (CI/CD)**: OpenShift এর ইনবিল্ট CI/CD ফিচার ডেভেলপারদের জন্য কোড ডেপ্লয়মেন্ট সহজ এবং দ্রুত করে তোলে।
সিকিউরিটি এবং রোল-বেসড অ্যাক্সেস কন্ট্রোল (RBAC): OpenShift ব্যবহারকারীদের অ্যাক্সেস এবং রোল নিয়ন্ত্রণে বিল্ট-ইন সিকিউরিটি ব্যবস্থা প্রদান করে।
- **Scalable microservices architecture**: একটি বড় অ্যাপ্লিকেশনকে ছোট ছোট স্বাধীন Microservices-এ ভাগ করা হয় এবং প্রয়োজন অনুযায়ী প্রতিটি সার্ভিসকে আলাদাভাবে স্কেল (বাড়ানো/কমানো) করা যায়।
- **Web Console and CLI**: ব্যবহারকারীদের জন্য একটি ইউজার-ফ্রেন্ডলি ওয়েব কনসোল এবং ক্লাই (CLI) প্রদান করে, যা ব্যবস্থাপনা এবং ডেপ্লয়মেন্টের কাজ সহজ করে দেয়।





## Security Context and Pod Security:

OpenShift এবং Kubernetes-এ Security Context এবং Pod Security Policy (PSP) হল দুটি গুরুত্বপূর্ণ নিরাপত্তা কৌশল, যা Pods এবং কনটেইনারগুলির নিরাপত্তা নিশ্চিত করতে সহায়ক। নিচে এই দুটি ধারণার ব্যাখ্যা, বৈশিষ্ট্য এবং উদাহরণ আলোচনা করা হলো। 

### 1. Security Context:
Security Context হলো Pod বা Container-এর নিরাপত্তা সেটিংস, যা নির্ধারণ করে কন্টেইনার কোন ব্যবহারকারী হিসেবে চলবে, কী অনুমতি পাবে এবং কোন নিরাপত্তা সীমাবদ্ধতা প্রযোজ্য হবে।

#### বৈশিষ্ট্য: 
- runAsUser → কোন UID দিয়ে Container চলবে
- runAsGroup → কোন GID ব্যবহার হবে
- fsGroup → Volume-এর ফাইল পারমিশন গ্রুপ
- allowPrivilegeEscalation → privilege escalation বন্ধ করা
- readOnlyRootFilesystem → Root filesystem read-only করা
- capabilities → Linux capabilities সীমিত করা



#### Example: 

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:  # Pod-level Security Context
    runAsUser: 1001
    runAsGroup: 3000
    fsGroup: 1001
    runAsNonRoot: true
    supplementalGroups:
      - 4000

  containers:
  - name: secure-container
    image: nginx:latest  # image: nginxinc/nginx-unprivileged
    securityContext:  # Container-level Security Context
      allowPrivilegeEscalation: false
      privileged: false
      readOnlyRootFilesystem: true

      capabilities:
        drop:
          - ALL
        add:
          - NET_BIND_SERVICE

      seccompProfile:
        type: RuntimeDefault

    ports:
      - containerPort: 80

    volumeMounts:                        # ← added
      - name: cache
        mountPath: /var/cache/nginx
      - name: run
        mountPath: /var/run
      - name: tmp
        mountPath: /tmp

  volumes:                               # ← added
    - name: cache
      emptyDir: {}
    - name: run
      emptyDir: {}
    - name: tmp
      emptyDir: {}
```


### 2. Pod Security Policy (PSP): Deprecated
Pod Security Policy (PSP) হল একটি নিরাপত্তা কৌশল যা Kubernetes ক্লাস্টারে Pods-এর নিরাপত্তা বৈশিষ্ট্যগুলিকে নিয়ন্ত্রণ করে। এটি Pods তৈরি করার সময় নির্দিষ্ট নিরাপত্তা বিধিনিষেধ এবং প্যারামিটারগুলি নির্ধারণ করে। যা RBAC এর মাধ্যমে পরিচালিত হয়।


#### বৈশিষ্ট্য: 
- Privileged container নিষিদ্ধ করা
- UID range নির্ধারণ
- SELinux policy প্রয়োগ
- Volume type সীমাবদ্ধ করা
- Privilege escalation বন্ধ করা


#### Example: 

```yaml
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted-psp
spec:
  privileged: false
  allowPrivilegeEscalation: false

  # Privileged capabilities নিষিদ্ধ
  requiredDropCapabilities:
    - ALL

  allowedCapabilities: []

  # Host access restrictions
  hostNetwork: false
  hostIPC: false
  hostPID: false

  # User policy
  runAsUser:
    rule: MustRunAs
    ranges:
    - min: 1000
      max: 2000

  # SELinux policy
  seLinux:
    rule: RunAsAny

  # Filesystem group policy
  fsGroup:
    rule: MustRunAs
    ranges:
    - min: 2000
      max: 3000

  # Supplemental groups
  supplementalGroups:
    rule: RunAsAny

  # Read-only root filesystem
  readOnlyRootFilesystem: false

  # Allowed volume types
  volumes:
    - configMap
    - secret
    - emptyDir
    - persistentVolumeClaim
    - projected
    - downwardAPI
```


Security Context এবং Pod Security Policy (PSP) OpenShift এবং Kubernetes-এ নিরাপত্তা নিশ্চিত করার জন্য গুরুত্বপূর্ণ উপাদান।


> [!NOTE]  
> **Kubernetes v1.25 থেকে PSP remove করা হয়েছে।**  
> এর পরিবর্তে বর্তমানে ব্যবহৃত হয়:  
> - Pod Security Admission (PSA) (Kubernetes)  
> - Security Context Constraints (SCC) (OpenShift)  


### 3. OpenShift Security Context Constraints (SCC):

OpenShift-এর SCC Kubernetes PSP-এর বিকল্প হিসেবে কাজ করে।


_SCC নির্ধারণ করতে পারে:_
- Container root হিসেবে চলতে পারবে কি না
- Privileged mode অনুমোদিত কি না
- Host Network / Host PID ব্যবহার করা যাবে কি না
- SELinux Context
- UID/GID সীমাবদ্ধতা


```yaml
apiVersion: security.openshift.io/v1
kind: SecurityContextConstraints
metadata:
  name: custom-restricted-scc

allowPrivilegedContainer: false
allowPrivilegeEscalation: false

# Host access restrictions
allowHostDirVolumePlugin: false
allowHostIPC: false
allowHostNetwork: false
allowHostPID: false
allowHostPorts: false

# Capabilities restrictions
requiredDropCapabilities:
  - ALL

defaultAddCapabilities: null
allowedCapabilities: []

# Container run policy
readOnlyRootFilesystem: false

# User ID restrictions
runAsUser:
  type: MustRunAsRange
  uidRangeMin: 1000
  uidRangeMax: 2000

# SELinux policy
seLinuxContext:
  type: MustRunAs

# Filesystem group policy
fsGroup:
  type: MustRunAs
  ranges:
    - min: 2000
      max: 3000

# Supplemental groups
supplementalGroups:
  type: RunAsAny

# Allowed volume types
volumes:
  - configMap
  - downwardAPI
  - emptyDir
  - persistentVolumeClaim
  - projected
  - secret

# Priority
priority: 10

# Users or service accounts
users:
  - system:serviceaccount:myproject:default

groups:
  - system:authenticated
```



OpenShift হলো Kubernetes-এর একটি enhanced enterprise version, যা DevOps workflow সহজ করে এবং production-grade security ও automation প্রদান করে।



workaround if type providers conflict with entity framework
```sql
CREATE TABLE public."Inspections" (
    retail text NOT NULL,
    snow_rate integer NOT NULL,
    lighting_rate integer NOT NULL,
    rooftop_rate integer NOT NULL
);

ALTER TABLE public."Inspections" OWNER TO dmg;
ALTER TABLE ONLY public."Inspections"
    ADD CONSTRAINT "PK_Inspections" PRIMARY KEY (retail);
```